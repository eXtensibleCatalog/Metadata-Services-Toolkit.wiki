  * [Try the Demo](http://demo.extensiblecatalog.org/)
  * [Downloads](Downloads)
  * Installing the Toolkit
    * [Hardware Requirements](HardwareRequirements)
    * Installing 3rd Party Tools
      * [Installing the Java SE Development Kit](InstallandCustomizejava)
      * [Installing and Customizing Tomcat](InstallandCustomizetomcat)
      * [Installing the MySQL Server](InstallMysql)
    * Installing the Metadata Services Toolkit
      * [In Windows](InstallinWindows)
      * [In Unix](InstallinUnix)
    * Configuring
      * [Configuring the MST](MstConfig)
      * [Configuring Tomcat](TomcatConfig)
      * Configuring MySQL
        * [MySQL Permissions](MysqlPermissions)
        * [MySQL Configurations](MySQLConfigurations)
      * [Configuring server](ServerConfig)
    * Starting the MST
      * [In Windows](StartinWindows)
      * [In Unix](StartinUnix)
    * [Uninstalling and Reinstalling the MST](MstUninstall)
    * [Upgrading the MST](MstUpgrade)
    * [Useful Info](UsefulInfo)
  * Using the Toolkit
    * [Setting Up the MST](MstSetup)
    * [Managing Users](UserManagement)
    * [Managing the Repository](RepositoryManagement)
    * [Harvesting Metadata](MetadataHarvesting)
    * [Optimizing the SOLR Index](OptimizeSolrIndex)
    * [Adding and Upgrading Metadata Services](Metadata)
    * [Controlling the Data Flow](DataflowControl)
    * [Browsing Metadata Records](RecordsBrowsing)
    * [Viewing Logs](LogViewing)
    * [Verifying Record Counts](verifyRecordCounts)
    * [Status Bar](StatusBar)
  * Services
    * [What is a service?](ServicesExplained)
    * [What are Configuration 1 and Configuration 2?](https://docs.google.com/document/d/1aZ2o1b3oUclCmeAC1G7kcZ8sWUiDqZ-ZvKfoyIY5mSQ/edit)
    * XC MARCXML Normalization
      * [Intro to Normalization Service](NormserviceIntro)
      * [Configuring the Normalization Service](NormConfiguration)
      * [Bibliographic Record Steps](BibrecordSteps)
      * [Holdings Record Steps](HoldrecordSteps)
      * [Normalization Recommended Default Settings](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdFhwYWtlMTJpQWJqc2ptdFJtei05Wnc)
      * [9XX fields for MARCXML Normalization](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdFlZR09tZlhqb3NIcXdXWHFnZC1melE&hl=en_US)
      * [Leader 06 mappings](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdE9aMHZVLTEzbXJaU0FXOW1kUnI3SEE&hl=en_US)
      * [007/00 mappings](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdGxyZWgxa0h0TUE3aHg2TlctNWVfNkE&hl=en_US)
      * [008/23 mapping](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdGY2OGZUZVpjWTZpcFNHUDNaYVJjWnc&hl=en_US)
      * [MARCXML Normalization 2 Embedded Holdings Staging](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdDZtMVZmNW9wbDBVZEtKWWRvWHc0TEE&hl=en_US)
    * MARCXML to XC Transformation
      * [Intro to Transformation Service](TranserviceIntro)
      * [Transformation Service Default Settings](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdGwxVVBIeEY5Z0lpN0daRHhzUWY3WlE)
      * [Transformation Service Mapping Table](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdFVwODhobWl5Q3RCdWl0Z1RkdFZLUXc&hl=en_US)
      * [Mapping 7XX with 2nd indicator 2](https://docs.google.com/document/d/1I2k17F_2Qqen1VIa-9MWqW5NuXQ75Bu3Z3D67GD14Us/edit?hl=en_US)
      * [XC Role Translation Table](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdElSVUQ2Q25yeHdOQkwxUjRaSnJBX1E&hl=en_US)
      * [XC Subject Attributes](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdEd3ZGVLMXlaZXFBd0tTOGQ3eGhOS1E&hl=en_US)
      * [Authority Link Attributes](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdG9NREdpQjFKN1I0RGpuZzVQRlhwaHc&hl=en_US)
      * [Identifier Tokens](https://docs.google.com/spreadsheet/ccc?key=0ArAewjrTTKSUdHhtNXRPbmU2Q3pRaDk2VXlxYk1KX1E&hl=en_US)
    * DC to XC Transformation
      * [Mappings](Mappings)
      * [Example Input and Output Records](ExampleRecords)
    * MARC Aggregation
      * [Intro](MarcAggIntro)
      * [Match Points (w/ error cases)](MarcAggMatchPointsAndErrorCases)
      * [Merging](MarcAggMerging)
      * [Implementation Design](MarcAggArchitecture)
    * Multiple Instances of the Same Service
      * [How to install multiple instances of the same service](MultipleServiceInstances)
    * Harvesting from an MST Service
      * [How to harvest from an MST Service](HarvestingFromMSTServices)
  * How To Implement a Service
    * [Quick and Dirty Tutorial](HowToImplementService)
    * [Details on the process method](http://www.extensiblecatalog.org/doc/MST/api/xc/mst/services/impl/GenericMetadataService.html#process%28xc.mst.bo.record.InputRecord%29)
    * [Testing your service](ServiceFileSystemTesting)
    * AdvancedFeatures
    * [Contribute to a core service](CoreServices)
  * [About the XC Schema](XCSchema)
  * [MST Frequently Asked Questions](https://docs.google.com/document/d/1adiBJNVyq-q1SVOHkj4fvWgx9LozZY4j2blisZqPY4k/edit)
  * [Performance Results](PerformanceResults)
    * RecordBreakdown
    * [MySQLCustomizations](MySQLCustomizations)
  * [Release Notes](ReleaseNotes)
  * [Next Coding Period Summary](CodeSprints)
  * [Glossary](GeneralGlossary)
  * Developer ScratchPad
    * ServerChart
    * Transformation 1.0
      * TransformationDocumentationNotes
      * new
        * TransformationDocumentation
      * old
        * AdditionalWorksAndExpressions
        * Transformation Service Documentation
        * TransformationServiceSteps
          * [Mapping Instructions](TransformationServiceStepsInstructions)
          * [Bibliographic](TransformationServiceStepsBib)
          * [Holdings](TransformationServiceStepsHoldings)
          * [VoyagerItem](TransformationServiceStepsVoyagerItem)
          * [MARCHoldingsItemData](TransformationServiceStepsMARCHoldingsItemData)
        * XcRoleTranslationTable
    * AggregationServices
      * MarcAggregation
        * [MySQL Tuning for MAS](MySQLTuning)
        * [Scratch Pad](MarcAggScratchPad)
      * TransformationTwoPointOh
      * old
        * FirstIteration
        * PriorDesign
    * [PackagingMST](PackagingMST)
    * 1.0 Decisions
      * RepositoryUpdatesDeletes
      * RecordCountProblems
      * [UIChanges](UIChanges)
      * ServiceUpdates
      * [LogsUI](LogsUI)
    * ReleaseWork
    * QuickInstallNotes
    * MST Implementation Details
      * OaiIdIndexAlgorithm
      * CacheDetails
      * MessageHandling
      * ServiceTests
      * ProcessingStepsExplained
      * [ResumptionToken->completeListSize](ResumptionToken#completeListSize)
      * UpdateDelete
      * OaiPmhImpl
    * record counts
      * RecordCountsOnePtTwoPtOne
      * [in production](RecordCounts)
      * [how to log and display](LoggingRecordCounts)
      * RecordCountsOnePtZero
      * RecordCountTestRestarted
      * UrRecordCounts
      * RecordCountTesting
      * TransformationWackiness
    * OaiImplementation
    * Testing
      * [randys-30](Randys30)
      * RegressionTests
    * QuickRef
    * UnicodeNormalization
    * LoggingHelp
    * CodeFormatPolicy
    * SvnBranchingStrategy
    * MultipleEclipseWorkspaces
    * DeleteReaddServiceForRetest
    * FileHarvests
    * CharsetEncodingWithEric
    * DrupalSolrOptimization
      * WorkPlan
      * MetricsForAssessment
      * IdeasForImprovement
      * RandomNotes
  * [Wiki en español](WikiEspanol)
    * Servicios
      * [Qué es un Servicio de Metadatos?](ExplicacionServicios)
      * Servicio de Normalización XC MARCXML
        * [Introducción al Servicio de Normalización](IntroServNorm)
        * [Cómo configurar el Servicio de Normalización](ConfigNorm)
        * [Servicio de Normalización para Bibliográficos MARCXML](PasosNorm)
        * [Servicio de Normalización para Ejemplares MARCXML](PasosNormEj)
      * Servicio de Transformación MARCXML a Esquema XC
        * [Introducción al Servicio de Transformación](IntroServTrans)
        * [Modificaciones en el Servicio de Transformación](ModTrans)
      * Servicio de Agregación MARC
        * [Introducción al Servicio de Agregación MARC](IntroAgreg)
        * [Servicio de Agregación MARCXML. Glosario](MASGlosario)
        * [Servicio de Agregación MARCXML. Puntos de comparación (y errores detectados)](MASComp)
