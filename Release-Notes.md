### 7.2.1
* [#283](/ipjohnson/Grace/issues/283) - Implemented IExportStrategyProviderAttribute to allow for custom strategy attributes
* [#277](/ipjohnson/Grace/issues/277) - fixed issue where attribute is being processed twice.

### 7.2.0
* [#266](/ipjohnson/Grace/issues/266) - Fixed typo in method name GetMemeberType
* [#264](/ipjohnson/Grace/issues/264) - Added option to do non-rooted singleton dependencies
* [#261](/ipjohnson/Grace/issues/261) - Adjust AttributeUsage for ExportAttribute
* [#256](/ipjohnson/Grace/issues/256) - SingletonPerKey disposing per request in Aspnet
* [#255](/ipjohnson/Grace/issues/255) - Add the ability to prioritize decorators
* [#254](/ipjohnson/Grace/issues/254) - ExportDecorator signature changed to return configuration object

### 7.1.1 
* [#245](/ipjohnson/Grace/issues/245) - Change to the activation type returned when exporting `<object>` constant
* [#241](/ipjohnson/Grace/issues/241) - fix for GetPropertiesFromObject to return base properties
* [#176](/ipjohnson/Grace/issues/176) - @uygary completed PR to use nameof through out the code base (thanks!)

### 7.1.0
* [#230](/ipjohnson/Grace/issues/230) - fix for `Scoped<>` where it wasn't working correct in IEnumerable
* [#229](/ipjohnson/Grace/issues/229) - fix for generic type with complex constraint
* [#228](/ipjohnson/Grace/issues/228) - add SingletonPerKey lifestyle

### 7.0.0
* [#218](/ipjohnson/Grace/issues/218) - fix for using multiple MetadataAttribute on one class
* [#217](/ipjohnson/Grace/issues/217) - add logo for Grace from @silkfire
* [#216](/ipjohnson/Grace/issues/216) - throw exception when registering closed implementation as open exports
* [#214](/ipjohnson/Grace/issues/214) - fix for parameters with default struct values
* [#213](/ipjohnson/Grace/issues/213) - order of IEnumerable with open and closed exports now are in order of registration (breaking change)
* [#212](/ipjohnson/Grace/issues/212) - fix for WhatDoIHave not showing keyed exports
* [#209](/ipjohnson/Grace/issues/209) - Change support for custom LifetimeScope construction (breaking change)
* [#208](/ipjohnson/Grace/issues/208) - Change default scope provider support (breaking change)
* [#207](/ipjohnson/Grace/issues/207) - IExportLocatorService inherit IServiceProvider
* [#206](/ipjohnson/Grace/issues/206) - Asp.Net Core 3.0 support
* [#205](/ipjohnson/Grace/issues/205) - Add ByKeyed&lt;T&gt; extention

### 6.4.2
* [#192](/ipjohnson/Grace/issues/192) - Fix for issue with exported decorators
* [#193](/ipjohnson/Grace/issues/193) - Add ExportAsKeyed C# extension
* [#194](/ipjohnson/Grace/issues/194) - Add registration methods for non generic registration.

### 6.4.1
* [#186](/ipjohnson/Grace/issues/186) - Fix for issue with PerScopeSingleton, keyed and required = false
* [#185](/ipjohnson/Grace/issues/185) - Fix for custom wrapped, keyed exports resolved directly from the container
* [#181](/ipjohnson/Grace/issues/181) - Import Attribute processing by default for constructor parameters


### 6.4.0
* [#172](/ipjohnson/Grace/issues/172) - fixed issue where IInjectionScope is not returned when resolved directly from scope
* [#170](/ipjohnson/Grace/issues/170) - wrong scope used when multiple child scopes used
* [#169](/ipjohnson/Grace/issues/169) - Add IMissingDependencyExpressionProvider
* [#160](/ipjohnson/Grace/issues/160) - PR for adding method injection info

### 6.3.4
* [#159](/ipjohnson/Grace/issues/159) - Adding support for Source Link
* [#156](/ipjohnson/Grace/issues/156) - Fix for circular reference with factory.

### 6.3.3
* [#149](/ipjohnson/Grace/issues/149) - Fix for decorator application

### 6.3.2
* [#148](/ipjohnson/Grace/issues/148) - Fix for bulk registration ByInterface
* [#151](/ipjohnson/Grace/issues/151) - Fix for race condition in ReflectionService.GetPropertiesFromObject
* [#151](/ipjohnson/Grace/issues/151) - Fix to locate from context if no dependency found 

### 6.3.1
* [#138](/ipjohnson/Grace/issues/138) - Fix bug in dynamic constructor resolution when specifying parameters 
* [#145](/ipjohnson/Grace/issues/145) - Fix problem with keyed generic resolution

### 6.3.0
* [#120](/ipjohnson/Grace/issues/120) - Add ExportInitialize&lt;T&gt; for cross cutting initialization
* [#119](/ipjohnson/Grace/issues/119) - Fix ImportAttribute key problem
* [#118](/ipjohnson/Grace/issues/118) - Fix ImportMembers base properties not being injected
* [#116](/ipjohnson/Grace/issues/116) - Add ExcludeTypeFromAutoRegistration
* [#115](/ipjohnson/Grace/issues/115) - Created Grace.Factory to be similar to NInject
* [#113](/ipjohnson/Grace/issues/113) - Add ExportExpression to allow for more complex registrations
* [#112](/ipjohnson/Grace/issues/112) - Add DefinesNamedScope to match NInject

### 6.2.3
* [#111](/ipjohnson/Grace/issues/111) - Fixes problem with ASP.Net Core 2.0 support

### 6.2.2
* [#109](/ipjohnson/Grace/issues/109) - Best matching constructor selection take known values into account
* [#108](/ipjohnson/Grace/issues/108) - Dynamic constructor selection bug not inspecting correct type
* [#107](/ipjohnson/Grace/issues/107) - Simplified property injection IL
* [#106](/ipjohnson/Grace/issues/106) - Add UsingFallbackExpression to result expression
* [#105](/ipjohnson/Grace/issues/105) - Create generic base strategy for easy strategy extensions
* [#100](/ipjohnson/Grace/issues/100) - `ImmutableLinkedList<T>` implement `IReadOnlyList<T>`
* [#99](/ipjohnson/Grace/issues/99) - Carrylocate key through wrappers

### 6.2.1
* [#44](/ipjohnson/Grace/issues/44) - Adding IfNotRegistered and OnlyIf methods for Export methods
* [#95](/ipjohnson/Grace/issues/95) - Adding AddModule method for registration block

### 6.2.0
* [#83](/ipjohnson/Grace/issues/83) - Support clearing exports from registration block
* [#87](/ipjohnson/Grace/issues/87) - Strongly typed Metadata support
* [#89](/ipjohnson/Grace/issues/89) - Deprecate ExportInstance(delegate) methods
* [#90](/ipjohnson/Grace/issues/90) - Disposal order incorrect for Singleton
* [#91](/ipjohnson/Grace/issues/91) - Fix for `Func<IEnumerable<T>`
* [#92](/ipjohnson/Grace/issues/92) - Lifestyle disposal for Generic exports

### 6.1.0
* [#74](/ipjohnson/Grace/issues/74) - Allow null return from factory when not required or default provided 
* [#75](/ipjohnson/Grace/issues/75) - Convert project to vs 2017
* [#76](/ipjohnson/Grace/issues/76) - Simplifying unique id creation
* [#77](/ipjohnson/Grace/issues/77) - Add lifestyle support for concrete auto registration
* [#78](/ipjohnson/Grace/issues/78) - Add support for dynamically picking constructor based on context
* [#79](/ipjohnson/Grace/issues/79) - Configure constructor selection per export not just per container
* [#80](/ipjohnson/Grace/issues/80) - Support property injection for more complex scenarios
* [#84](/ipjohnson/Grace/issues/84) - Bug fix for complex missing export scenario 

### 6.0.1
* [#72](/ipjohnson/Grace/issues/72) - Generate smaller unique strings 
* [#73](/ipjohnson/Grace/issues/73) - Fix for VS 2017 Android project nuget package

### 6.0.0
* [#67](/ipjohnson/Grace/issues/67) - Fixes problem with recursive loop when applying decorator before lifestyle.
* [#68](/ipjohnson/Grace/issues/68) - Make ImportMember return IExportRegistrationBlock 
* [#69](/ipjohnson/Grace/issues/69) - Handle null from GetAttributes
* [#70](/ipjohnson/Grace/issues/70) - Add digital signature for assemblies
* [#71](/ipjohnson/Grace/issues/71) - Add support for exporting and locating by name only no type.

### 5.1.0
* [#54](/ipjohnson/Grace/issues/54) - shorten message for recursive exceptions
* [#55](/ipjohnson/Grace/issues/55) - make property and parameter name lookup case agnostic
* [#56](/ipjohnson/Grace/issues/56) - Add Inject method to inject properties and methods of constructed objects.
* [#57](/ipjohnson/Grace/issues/57) - Add TrackDisposableTransient option to container configuration
* [#58](/ipjohnson/Grace/issues/58) - Add property to ICompiledLifestyle to categorizes lifestyle as transient, scoped, or singleton
* [#59](/ipjohnson/Grace/issues/59) - Fix typo in method name for ICompiledLifestyle
* [#61](/ipjohnson/Grace/issues/61) - Add conditions for decorators
* [#62](/ipjohnson/Grace/issues/62) - Add support for `Func<Type,object>`
* [#63](/ipjohnson/Grace/issues/63) - Check IExportLocatorScope for missing dependencies
* [#64](/ipjohnson/Grace/issues/64) - Add Use method to WithCtorParam interface
* [#65](/ipjohnson/Grace/issues/65) - Add WithCtorParam for decorator

### 5.0.0
[Change Notes](/ipjohnson/Grace/blob/master/Changes-For-5.0.md) - this release is a major rework/rewrite.
