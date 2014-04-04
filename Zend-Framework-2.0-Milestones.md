If you have not done so yet, please read the requirements.

The following is a list of milestones for Zend Framework 2.0. The milestones listed are not comprehensive; instead, they detail initiatives that have cross-cutting concerns across the framework or which affect a large subset of components. Other refactoring and work will likely be done in parallel with these initiatives (e.g., "Zend\\Cache" and "Zend\\Uri" both have discussions and refactoring occurring at the time this is being written).

Additionally, these milestones are not providing implementation details. Each details the problems and concerns about the components targetted, and a list of goals. In most cases, the goals include profiling and analysis of the components in order to generate proposals for improvement and refactoring. A milestone will be considered as complete once the proposals are accepted and implemented in the ZF2 master branch.

In some cases, milestones may be done in parallel. In such cases, separate branches will be created and maintained for these initiatives.

***The general theme throughout these milestones is narrowing the scope of components, and ensuring a proper separation of concerns between components.***

Milestone: Autoloading & Plugin Loading
---------------------------------------

Proposals Ready

Proposals for autoloading and plugin loading are now available:

-   Proposal For Autoloading in ZF2
-   Proposal For Plugin Loading in ZF2

Profile autoloading and plugin loading, and develop one or more alternate approaches to improve performance. The current approaches to autoloading and plugin loading are non-optimistic, and with poorly defined include\_paths or large prefix-path stacks, negatively impact performance.

Additionally, plugin loading usage is difficult to document and understand for many, particularly the way the plugin prefix stack operates. Currently, the fact that plugins operate on a stack, and that the stack may or may not be manipulated automagically by other functionality in the framework, leads to confusion as to what plugin will be loaded. In general, plugins should be registered explicitly by name to avoid confusion.

Ideas already identified for consideration include:

-   Autoloading:
    -   Explicit class =\> file maps
        -   Additionally, potentially caching class =\> file maps in in-memory caches such as APC, Zend Server's Shm cache, or memcached
-   Plugin loading:
    -   short name =\> classname file maps
    -   caching "failure" lookups that are expired only on addition of new plugin paths

Once approaches are finalized, identify what components in ZF are affected, and refactor these to use the new approaches.

### Goals

-   Eliminate stat calls when using an opcode cache, or reduce by a significant number (\> 10%).
-   Simplify documentation of and use of plugin loading. Examples of plugin loading should be succinct, and understood in a single reading.

Milestone: Exceptions
---------------------

Proposal Ready

A formal proposal for how ZF2 exceptions should be defined has been posted:

-   Proposal for Exceptions in ZF2

The Zend Framework 1.X series standardized on a single exception class per component and/or subcomponent, with all exceptions deriving from "Zend\_Exception". While this seemed useful at first, in practice it's rare (and typically pointless) to catch exceptions at that top-level. Additionally, having all exceptions derive from a single exception class means that we cannot extend more meaningful exceptions such as "InvalidArgumentException", "DomainException", etc. – all of which could be useful for generic try/catch blocks.

During the PHP Standards working group meeting in 2009, this topic was raised. PEAR is planning on the following:

-   Each component defines a marker "Exception" interface
-   A variety of other exception classes would be created, each implementing the component's "Exception" interface, but extending either the base "Exception" class or a more specific SPL exception class.
-   Subcomponents could also define their own exceptions.

This provides more flexibility in implementation. Additionally, it obviates the need for translatable exceptions in most cases, as the exception name can typically be descriptive of the condition – and documentation can provide language-specific explanations of the exceptions.

### Goals

-   Define marker exceptions for all components
-   Analyze what exceptions are thrown, and create specific exception types to cover the general cases

Milestone: Testing
------------------

In the unit test suite, we have several issues needing to be addressed:

-   A number of components write to the directories in which they reside. This is problematic for those bundling ZF for distribution – particularly Linux distributions, but also for LAMP bundles where the directory owner may differ from the user running the tests. All tests that write to the filesystem should write to the system temporary directory.
-   A number of test suites define classes consumed solely within their test suite – often defining them directly within the same file as the test case class. To make these re-usable, autoloadable, and to follow our own best practices (one class per file), these should be moved into their own file and within a directory that may be autoloaded. We have decided to use the directory "TestAsset" within each component for this purpose.
-   A number of test suites have non-class test assets (configuration files, XML files, etc.). We have typically standardized on using a "\_files" directory per-component for these assets; however, we need to review each component and verify that such assets are properly placed.
-   We want to investigate the possibility of running tests in parallel. This could significantly impact efforts at continuous integration, allowing us to identify problems due to new code additions early.
-   Many test suites use large amounts of RAM and/or CPU. We wish to profile these suites to determine what the bottlenecks are, and whether the test suites may be doing more work than they should in order to test functionality.
-   In many cases, it would be nice to execute a component's test suite as well as all components depending on it (to ensure code changes do not affect dependent components). Currently, we have no infrastructure for this. (Solving this could also assist with Continuous Integration efforts.)

### Goals

-   Ensure all test suites writing to the filesystem write to the system temporary directory (and perform cleanup when complete)
-   Ensure all test asset classes are moved to individual class files under a "TestAsset" namespace of the component's test suite.
-   Ensure all non-class test assets are in a "\_files" hierarchy of their component's test suite.
-   Profile resource-consuming test suites and attempt to improve them.
-   Investigate the possiblity of running tests in parallel.
-   Develop scripts/techniques for testing both a given component as well as all components dependent on that component.

Milestone: MVC
--------------

Zend Framework's MVC layer comprises a variety of components: "Zend\\Application", "Zend\\Controller", "Zend\\Layout", "Zend\\View", and "Zend\\Form" being the most used and most visible. What follows is a quick summary of the issues seen in the current designs of these components, and is meant to serve as a starting point for proposals for refactoring each.

### MVC: Controller Layer

ZF's MVC is powerful and flexible, but also presents a difficult workflow for newcomers to understand and fully utilize. It suffers from some anti-patterns (e.g., "Zend\_Controller\_Front" is a singleton; access to the helper broker is only via protected member, and it cannot be injected; etc.). Many of its compelling features also introduce unwanted performance degradations, but the architecture makes it difficult to opt-out of these features cleanly if you wish to optimize your application for performance.

-   Module support has always been tacked-on at best. It is difficult to create modular applications due to lack of clear examples. Additionally, configuring modules, and having module-specific workflows are hard to accomplish with the current codebase.
-   The ability to execute multiple actions is of dubious use. While it could potentially allow building widgetized sites, it also promotes the idea of coding business logic into the controller layer (instead of the model layer), and introduces performance degradation. A better approach is via a combination of models and view helpers – but clear, concise examples of how to do this need to be developed.
-   Error handling is done via the aforementioned multiple action execution. This should likely be moved to an exception handler registered via the front controller, which would make it simpler to provide custom error pages and break out of the dispatch execution.
-   Actions should also be able to force a response to be delivered immediately. Currently, this is done through hacks such as calling "exit()" or "die()" – but at any point, any piece of code should be able to indicate that the response is complete and ready to be returned.

### MVC: View Layer

The View layer suffers from having too many responsibilities: tracking variables, filters, and helpers, as well as being responsible for script lookup and rendering. Loading helpers is a huge performance bottleneck due to the combination of overloading and plugin loading. Additionally, the helper system is very difficult for newcomers to understand ("where is the "doctype" method defined? what arguments does it take?"). Views can only utilize PHP scripts currently – there are no conveniences provided for retrieving views from elsewhere (e.g., database, web service, etc.). Layouts are tacked onto the system, but provide little benefit over simply rendering a new view.

### MVC: Forms

Forms (and their subcomponents: elements, sub forms, display groups) have too many responsibilities. Each embeds at least one plugin loader, and proxies to those loaders to add prefix paths. Additionally, in most cases the plugins loaded are attached to internal chains – and these chains would provide more flexibility of implementation (and likely improve performance) if they could be handled as separate objects. The decorator pattern utilized should not be part of the form objects, but instead part of the view layer; the various form objects should be injected into decorator chains. This would help properly separate concerns (domain logic and presentation logic), and potentially simplify the story for designers cerating form markup.

### MVC: Zend\\Application

"Zend\\Application" is relatively new to the ZF ecosystem. In most cases, it is doing what is expected, but there are a couple areas for improvement.

-   Modules. "Zend\\Application" should be able to conditionally configure modules based on the current request.
-   Performance. Currently, loading resources introduces a new bottleneck; likely, these issues will be solved with improved plugin loading capabilities, however.

### MVC: Performance

The current front controller workflow is difficult to optimize for performance. Additionally, the heavy reliance on dynamically-loaded plugins tends to degrade performance due the number of stat calls performed in each request.

### Goals

-   Develop a comprensive set of proposals for refactoring of each component.
    -   Proposals must consider performance implications
    -   Proposals must consider education implications
    -   Proposals must consider modular usage
-   Implement all accepted proposals

Milestone: Documentation
------------------------

Proposals Ready

Proposals for documentation structure are now available:

-   

Documentation of components must follow a standard format, to ensure predictability and ensure completeness and quality. During this milestone we will determine the format to be used, and reorganize the documentation to follow this format – as well as update documentation where we find required segments of documentation missing.

### Goals

-   Each component should have:
    -   an introduction outlining the goals of the component
    -   a "quick start" showing the typical use case of the component. If the component will typically be configured and instantiated via bootstrapping, this should be shown as well.
    -   a section detailing configuration options
    -   a section detailing available methods, with examples
    -   a section of examples
-   For components having "plugins" – helpers, filters, validators, etc. – we will also need to determine a format for displaying these.

Milestone: I18n/L10n
--------------------

One selling point of Zend Framework is its rich internationalisation and localisation layers. However, these layers have a number of recurring issues:

-   Performance degradation. This is supposedly helped via optional caching; however, recent performance profiling shows that the caching generates no improvements when opcode caches are present, regardless of caching backend, indicating room for improvement. Additionally, in some cases we are coding solutions in userland PHP that now have ready solutions within the language itself (e.g., "DateTime" provides the bulk of functionality present in "Zend\_Date" at this time, and performs things such as calculations at the C-level).
-   Inconsistencies between ZF APIs and PHP APIs. As a concrete example, most PHP developers are very familiar with the formats accepted by PHP's "date()", "strtotime()", and "DateTime" functionality. However, "Zend\_Date" only understands ISO formats – leading to a disconnect. Wherever possible, PHP APIs should be honored, and other APIs provided as additional options to the functionality.
-   Due to a heavy usage of statics and global state, tests for components depending on "Zend\_Locale" or one of its dependent classes will often fail when running the full test suite or combinations of component test suites. "Zend\_Locale" needs to be refactored to make little to no use of statics and/or global state, to ensure proper isolation and encapsulation.

### Goals

-   Profile i18n/l10n components and determine where and when bottlenecks occur, and develop a plan for improving performance in these components.
-   Analyze components to determine if they duplicate native PHP functionality; if so, refactor or remove them.
-   Refactor "Zend\\Locale" (and potentially other i18n/l10n components) to no longer rely on static and/or global state, or to provide easier mechanisms for re-setting state.
