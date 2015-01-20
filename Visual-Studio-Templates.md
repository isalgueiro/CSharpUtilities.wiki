Read this to change Visual Studio templates: http://www.rhyous.com/2010/02/17/how-to-modify-the-default-new-class-template-in-visual-studio-2008/

* Locate the template in `%PROGRAMFILES(x86)%\Microsoft Visual Studio 12.0\Common7\IDE\ItemTemplates\CSharp\Code` and overwrite .cs file 
 * `Class.cs`is in `1033\Class` directory in VS 12 (2013)
* Run (as Administrator) `devenv /installvstemplates` in `%PROGRAMFILES(x86)%\Microsoft Visual Studio 12.0\Common7\IDE`