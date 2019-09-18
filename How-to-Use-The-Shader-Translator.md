Shader Translator can be used in following ways:

1.    Install the extension located at `Common_3/ThirdParty/OpenSource/hlslparser/Ext/ShaderTranslator/ShaderTranslator/bin/`. After that, we can directly use it from Visual Studio, which includes just right-clicking shader and it gives the option to Translate Shader.!

![ShaderTranslator](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/ShaderTranslator.png)

2.    To use WebInterface open `WebInterface.sln` and run it. It is located at `Common_3/ThirdParty/OpenSource/hlslparser/Web/WebTranslator`. Our WebInterface internally uses `Parser.exe` so before this compile Parser which is located at `Common_3/ThirdParty/OpenSource/hlslparser/Parser`

![ShaderTranslator](https://github.com/ConfettiFX/The-Forge/blob/master/Screenshots/ConfettiShaderTranslator.png)

3.    C# UI is available at `Common_3\ThirdParty\OpenSource\hlslparser\UI\HLSLParser\HLSLParser.sln`

4. Command line interface - executables is available at `Common_3\ThirdParty\OpenSource\hlslparser\Release\Parser.exe`:
   > hlslparser  <input_file1> <input_file2> ...

   Options:

   *  [-vs|-fs|-gs|-cs|-hs|-ds] - defines shader stage
   *  [-hlsl|-glsl|-msl] - defines target language
   *  -Fo <output_file> - defines output file
   *  -E <entry_name> - defines stage entry name
   *  -fvk-b-shift   - defines shift for b register in set
   *  -fvk-s-shift   - defines shift for s register in set
   *  -fvk-t-shift   - defines shift for t register in set
   *  -fvk-u-shift   - defines shift for u register in set