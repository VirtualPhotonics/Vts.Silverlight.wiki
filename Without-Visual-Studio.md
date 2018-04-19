<h1>Build, Test and Run the VTS without Visual Studio</h1>
<p>After&nbsp;pulling down the source code from GitHub&nbsp;and installing the prerequisites</a>, you can run the batch files to build the solution, run the unit tests and bring up the VTS GUI.</p>
<p>There&nbsp;is&nbsp;a batch files (.bat) in the root of the Vts folder for this purpose:</p>
<ul>
<li>SilverlightBuild.bat - Builds&nbsp;the main&nbsp;Silverlight projects in the solution</li>
</ul>
<p>The dlls are output to the build folder, the Silverlight unit tests and the GUI are run from a browser window.</p>
<p>To build the Silverlight projects:</p>
<ul>
<li>Run <strong>SilverlightBuild.bat</strong> as administrator</li>
<li>To run the Silverlight unit tests, open this html&nbsp;page in a browser:<br /> <span style="color: #008000;"><em>..\VTS\src\Vts.Test\Bin\Release\TestPage.html</em></span> <span style="color: #0000ff;"></span></li>
<li>To run the GUI open one of the following html pages in a browser:&nbsp;<br /> <span style="color: #008000;"><em>..\VTS\src\Vts.Gui.Silverlight\Bin\ReleaseWhiteList\TestPage.html (Web Version)</em></span><br /> <span style="color: #008000;"><em>..\VTS\src\Vts.Gui.Silverlight\Bin\Release\TestPage.html (Complete Version)</em></span></li>
</ul>