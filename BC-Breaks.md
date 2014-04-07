This document serves as a list of BC breaks between the 1.x series and 2.0.
 ------------------------------

Zend\_Loader\_Autoloader:

-   Added "un/registerPrefix()" methods. These will handle classes that have a
     vendor prefix.
-   Modified the "un/registerNamespace()" methods to handle PHP 5.3 namespaces,
     and not vendor prefixes. If you are using registerNamespace() and have not
     updated your code to use namespaces, you should update your calls to use
     registerPrefix() instead.
-   push/unshiftAutoloader() now accepts a third, boolean argument for indicating
     whether the autoloader is a namespace or prefix autoloader. By default, it
     assumes it's a namespace autoloader. If you are registering a prefix
     autoloader in this way, pass a boolean "true" value as the third argument.

Zend\_Config:

-   "Writer" renamed to "Writer\\AbstractWriter"
-   "Writer\_FileAbstract" renamed to "Writer\\AbstractFileWriter"
-   "Writer\_Array" renamed to "Writer\\ArrayWriter"

Zend\_Currency:

-   "Zend\_Currency" prefix now becomes "Zend\\Currency" namespace
-   "Zend\_Currency" becomes "Zend\\Currency\\Currency"
-   "CurrencyInterface" is renamed to "CurrencyServiceInterface"

Zend\_Log:

-   "Log" becomes "Logger"
-   "FactoryInterface" becomes "Factory"
-   Additionally, the factory() method's first argument is now optional,
     defaulting to "array()". If you have implemented this interface in the
     past, you will need to update your method signature.
-   "Filter\_Interface" becomes "Filter"
-   "Filter\_Abstract" becomes "Filter\\AbstractFilter"
-   "Filter\_Suppress" becomes "Filter\\SuppressFilter"
-   "Formatter\_Interface" becomes "Formatter"
-   "Writer\_Abstract" becomes "Writer\\AbstractWriter"
-   Created a new interface, "Writer"; typehint on this instead of
     "Writer\\AbstractWriter"

Zend\_Cache:

-   "Backend" renamed to "Backend\\AbstractBackend"
-   "Backend\_Interface" renamed to "Backend"
-   New interface created, "Frontend". Any previous typehints for
     "Zend\_Cache\_Core" should now be rewritten to "Zend\\Cache\\Frontend"
-   "Core" renamed to "Frontend\\Core"
-   "Backend\_ExtendedInterface" renamed to "Backend\\ExtendedBackend"
-   "Backend\_ZendServer" renamed to "Backend\\ZendServer\\AbstractZendServer"
-   "Backend\_Static" renamed to "Backend\\StaticBackend"
-   "Backend\_Test" renamed to "Backend\\TestBackend"
-   "Frontend\_Class" renamed to "Frontend\\ClassFrontend"
-   "Frontend\_Function" renamed to "Frontend\\FunctionFrontend"

Zend\_Locale:

-   Locale data resources moved from Locale/Data/ to Locale/Data/resources/

Zend\_Measure:

-   "Zend\_Measure" prefix now becomes "Zend\\Measure" namespace
-   "Zend\_Measure\_Abstract" becomes "Zend\\Measure\\AbstractMeasure"

Zend\_Memory:

-   "Zend\_Memory" prefix now becomes "Zend\\Memory" namespace
-   "Zend\_Memory" class and "Zend\_Memory::factory()" method are removed,
     "new Zend\\Memory\\MemoryManager(Zend\\Cache\\Frontend \$cache = null)" has to be used
     directly now.
-   "Zend\_Memory\_Container" prefix now becomes "Zend\\Memory\\Container" namespace
-   "Zend\_Memory\_Manager" becomes "Zend\\Memory\\MemoryManager"

Zend\_Filter:

-   "Filter" broken into "FilterChain" and "StaticFilter"
-   For filter chains, use the new FilterChain class
-   For static usage, use the new StaticFilter class
-   Additionally, "filterStatic()" was renamed to "execute()"
-   "FilterInterface" renamed to "Filter"
-   Interface now defines "\_\_invoke(\$value)" instead of "filter(\$value)". If
     you have created custom filters in the past, you will need to now implement
     Zend\\Filter\\Filter and rename your filter() method to \_\_invoke().
-   "Compress\_CompressInterface" renamed to "Compress\\CompressionAlgorithm"
-   "Compress\_CompressAbstract" renamed to "Compress\\AbstractCompressionAlgorithm"
-   "Encrypt\_Interface" renamed to "Encrypt\\EncryptionAlgorithm"
-   Added "toString()" method to the interface; please update implementing
     classes accordingly
-   "Word\_Separator\_Abstract" renamed to "Word\\AbstractSeparator"; please update
     extending classes accordingly.
-   Input:
-   "VALIDATE" constant removed in favor of "VALIDATOR" (already defined, but
     previously never used)
-   Class loading always uses namespaces now

Zend\_Validate:

-   "Validate" broken into "AbstractValidator", "ValidatorChain" and "StaticValidator"
-   "Zend\_Validate" prefix now becomes "Zend\\Validator" namespace
-   "ValidatorInterface" moved to "Zend\\Validator\\Validator"

Zend\_Uri

-   "Zend\_Uri" removed
-   "Zend\_Uri\_Adapter\_Http" becomes "Zend\\URI\\URL"
-   "Zend\_Uri::factory()" should be replaced with "new Zend\\URI\\URL()"
-   Zend\\URI\\URL can handle any URL scheme, not just Http & Https

Zend\_Http

-   "Zend\_Http\_" becomes Zend\\HTTP

Zend\_OpenId

-   "Zend\_OpenId\_" becomes Zend\\OpenID

Zend\_Server:

-   "Zend\_Server" prefix now becomes "Zend\\Server" namespace
-   "Zend\_Server\_Method" prefix now becomes "Zend\\Server\\Method" namespace
-   "Zend\_Server\_Reflection" prefix now becomes "Zend\\Server\\Reflection" namespace
-   "Zend\_Server\_Reflection" becomes "Zend\\Server\\Reflection\\Reflection"
-   "Zend\_Server\_Reflection\_Class" becomes "Zend\\Server\\Reflection\\ReflectionClass"
-   "Zend\_Server\_Reflection\_Function" becomes "Zend\\Server\\Reflection\\FunctionReflection"
-   "Zend\_Server\_Reflection\_Method" becomes "Zend\\Server\\Reflection\\ReflectionMethod"
-   "Zend\_Server\_Reflection\_Parameter" becomes "Zend\\Server\\Reflection\\ReflectionParameter"
-   "Zend\_Server\_Reflection\_ReturnValue" becomes "Zend\\Server\\Reflection\\ReflectionReturnValue"
-   "Zend\_Server\_Reflection\_Function\_Abstract" becomes "Zend\\Server\\Reflection\\AbstractFunction"

Zend\_Translator

-   "Zend\_Translator" prefix now becomes "Zend\\Translator" namespace
-   "Zend\_Translator" becomes "Zend\\Translator\\Translator"
-   "Zend\\Translator\\Adapter\\Array" renamed to "Zend\\Translator\\Adapter\\ArrayAdapter"
-   Translation adapter interface is now "Zend\\Translator\\Adapter"

Zend\_Acl

-   "Zend\_Acl\_Role\_Interface" becomes "Zend\\Acl\\Role"
-   "Zend\_Acl\_Role" becomes "Zend\\Acl\\Role\\GenericRole"
-   "Zend\_Acl\_Resource\_Interface" becomes "Zend\\Acl\\Resource"
-   "Zend\_Acl\_Resource" becomes "Zend\\Acl\\Resource\\GenericResource"
-   "Zend\_Acl\_Assert\_Interface" becomes "Zend\\Acl\\Assertion"
-   Acl class:
-   "add()" removed
-   "get()" renamed to "getResource()"
-   "has()" renamed to "hasResource()"
-   "inherits()" renamed to "resourceInherits()"
-   "remove()" renamed to "removeResource()"
-   "removeAll()" renamed to "removeResourceAll()"
-   Removed "getRegisteredResources()" method (marked as deprecated)

Zend\_Console

-   "Zend\_Console\_Getopt\_Exception" becomes "Zend\\Console\\GetoptException"

Zend\_Dom

-   "Zend\_Dom\_Query\_Result" becomes "Zend\\Dom\\NodeList"
-   "Zend\_Dom\_Query\_Css2Xpath" becomes "Zend\\Dom\\Css2Xpath"
-   "Zend\_Dom\_Query::query()" becomes "Zend\\Dom\\Query::execute()"

Zend\_Url

-   Component renamed to Zend\\URI, with class URL
-   Zend\\URI\\URL now provides comprehensive support for URLs, via parse\_url()
-   Removed Zend\_Url::factory(), and Zend\_Url\_Http as unnecessary.
-   "getUri()" becomes "generate()"
-   "check()" becomes "isValid()", and is no longer static
-   "fromString()" has been removed; simply pass to the constructor

Zend\_HTTP

-   Component renamed to Zend\_HTTP

Zend\_PDF

-   "Zend\_Pdf" prefix now becomes "Zend\\PDF" namespace
-   "Zend\_Pdf" class becomes "Zend\\PDF\\PDFDocument
-   "Zend\_Pdf\_Action\_Goto" becomes "Zend\\PDF\\Action\\GoToAction"

Zend\_Barcode

-   "Zend\_Barcode" prefix now becomes "Zend\\Barcode" namespace
-   "Zend\_Barcode" class becomes "Zend\\Barcode\\Barcode"
-   Barcode classes and renderers become case sensitive
-   "Pdf" barcode renderer becomes "PDF"
-   "Zend\_Barcode\_Object" return/parameter type is replaced with
     "Zend\\Barcode\\Object\\ObjectInterface" interface
     "Zend\\Barcode\\Object\\AbstractObject implements this interface and can be used
     for subclassing
-   Zend\\Barcode\\Object\\ObjectInterface doesn't include static setBarcodeFont() method
     which actually sets "default" font.
-   "Zend\_Barcode\_Renderer" return/parameter type is replaced with
     "Zend\\Barcode\\Renderer\\RendererInterface" interface
     "Zend\\Barcode\\Renderer\\AbstractRenderer implements this interface and can be used
     for subclassing
-   Barcode objects and renderers names are case sensitive now and must start with uppercase character

Zend\_Auth

-   Renamed to Zend\\Authentication
-   Zend\_Auth renamed to Zend\\Authentication\\AuthenticationService
-   Singleton removed from Zend\\Authentication\\AuthenticationService

Zend\_Service\_Abstract

-   Renamed to Zend\\Service\\AbstractService
-   Made set/getHttpClient() methods non-static
-   Added new set/getDefaultHTTPClient() static methods for setting global
     clients; can accept either a class name or instance. getHttpClient() will
     proxy to getDefaultHTTPClient() when no client is present.
-   Renamed Zend\_Service\_LiveDocx to Zend\\Service\\AbstractLiveDocx
-   Renamed Zend\_Service\_LiveDocx\_MailMerge to Zend\\Service\\LiveDocx\\MailMerge
-   Renamed Zend\_Service\_LiveDocx\_Exception to Zend\\Service\\LiveDocx\\Exception

Zend\_Search\_Lucene

-   "Zend\_Search\_Lucene" prefix now becomes "Zend\\Search\\Lucene" namespace
-   All "Zend\\Search\\Lucene\\Lucene" methods except static create(), open(),
     setDefault\*() and getDefault\*() methods are moved into new class "Zend\\Search\\Lucene\\Index"
-   "Zend\_Search\_Lucene\_Analysis\_TokenFilter" abstract class becomes
     "\\Zend\\Search\\Lucene\\Analysis\\TokenFilter\\TokenFilterInterface" interface
-   "Zend\_Search\_Lucene\_Document" class becomes "Zend\\Search\\Lucene\\Document\\Document"
-   "Zend\_Search\_Lucene\_Field" class becomes "Zend\\Search\\Lucene\\Document\\Field"
-   "Zend\_Search\_Lucene\_Document\_Html" class becomes "Zend\\Search\\Lucene\\Document\\HTML"
-   "Zend\_Search\_Lucene\_Search\_Highlighter\_Default" class becomes
     "\\Zend\\Search\\Lucene\\Search\\Highlighter\\DefaultHighlighter"

Zend\_Db

-   Zend\_Db becomes Zend\\DB
-   Zend\\DB\\Table becomes Zend\\DB\\Table\\Table
-   Various capitolization changes:
     Mysql -\> MySQL, Mysqli -\> MySQLi, Pdo -\> PDO, Pgsql -\> PGSQL, Oci -\> OCI, Ibm -\> IBM
     Mssql -\> MSSQL, Sqlite -\> SQLite, Sqlsrv -\> SQLSRV

Zend\_Mime:

-   Zend\_Mime becomes Zend\\Mime

Zend\_Mail:

-   Zend\_Mail becomes Zend\\Mail
-   See classes mapping for other names transformations

Zend\_Soap:

-   Zend\_Soap becomes Zend\\Soap
-   Zend\_Soap\_AutoDiscover becomes Zend\\Soap\\AutoDiscover\\AutoDiscover
-   Zend\_Soap\_Client becomes Zend\\Soap\\Client\\Client
-   Zend\_Soap\_Server becomes Zend\\Soap\\Server\\Server
-   Zend\_Soap\_Wsdl becomes Zend\\Soap\\WSDL\\WSDL
-   Zend\_Soap\_Wsdl\_Strategy\_Abstract becomes Zend\\Soap\\WSDL\\Strategy\\AbstractStrategy
-   Zend\_Soap\_Wsdl\_Strategy\_Interface becomes Zend\\Soap\\WSDL\\Strategy\\StrategyInterface
-   Wsdl -\> WSDL change within classes and methods names.

Zend\_Queue:

-   Zend\_Queue becomes Zend\\Queue
-   'adapterNamespace' \\Zend\\Queue\\Queue option and adapter name \\Zend\\Queue\\Queue constructor parameter are case sensitive now
-   'Array' adapter becomes 'ArrayAdapter'

Zend\_Service\_Twitter:

-   In the Search class, the method for searching has been renamed for search() to execute(). Method signature is still the same
