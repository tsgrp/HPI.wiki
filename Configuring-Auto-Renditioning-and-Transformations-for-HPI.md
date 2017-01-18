When configured properly, OpenContent will automatically generate PDF renditions needed to preview files in the Stage. See below for how to configure auto-renditioning.

## Alfresco (Internal JOD / OO Transformation Server)
1 - Make sure Alfresco is shut down. In ALFRESCO_HOME/tomcat/shared/classes/alfresco-global.properties, disable OpenOffice and enable the JOD Converter and set them on different ports.  Different ports isn't a requirement, but if you decide you want to have OOO instead of JOD, it makes switching easier.  Alfresco recommends that only one of these is enabled at a time.

```
ooo.enabled=false
ooo.port=8100
#Turn on Jod converter
jodconverter.enabled=true
jodconverter.portNumbers=8101
```

Note that the JOD converter will ignore documents over 8MB.  To change this, you can update the following settings:

```
content.transformer.JodConverter.extensions.doc.pdf.maxSourceSizeKBytes=50000
content.transformer.JodConverter.extensions.docx.pdf.maxSourceSizeKBytes=50000
jodconverter.taskExecutionTimeout=1200000
jodconverter.taskQueueTimeout=300000
```

Note that if you up the maxSourceSize parameters, you may also want to update the timeout values so that bigger documents have time to render.

2 - If you are using the Jod converter, add the following to alfresco-global.properties:

```
### HPI - Configure auto renditioning for Office mimetypes
content.transformer.complex.JodConverter.PdfBox.extensions.xlsm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.pptm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.xls.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.sldm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.xltx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.docx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.potx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.xlsx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.pptx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.xlam.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.ppt.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.docm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.xltm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.dotx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.sldx.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.ppsm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.ppam.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.dotm.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.doc.txt.supported=true
content.transformer.complex.JodConverter.PdfBox.extensions.ppsx.txt.supported=true
```
3 - When creating your content model, any types that should be automatically renditioned to PDF for display in the stage must have the following mandatory aspect:
```xml
<type name="my:type">
	<title>My Auto-Renditioning Type</title>
	<parent>cm:content</parent>
	...
	<mandatory-aspects>
		<aspect>tsg:renditioned</aspect>
	</mandatory-aspects>
</type>
```

## Alfresco (External Transformation Server)
Once you've installed the external transformation server, there are no additional configuration steps in HPI or OpenContent.  Simply install the transformation AMP to your alfresco repository and update your `alfresco-global.properties` to use the external transformation server:

```Properties
transformserver.username=user-here
transformserver.password=pwd-here
transformserver.url=http://mytransserver:8080/transformation-server
```

If configured properly, during startup you should see output like the following in the `alfresco.log` (near the end of all the startup output):

```
04:34:38,012 INFO  [org.alfresco.repo.management.subsystems.ChildApplicationContextFactory] [localhost-startStop-1] Starting 'transformationserver' subsystem, ID: [transformationserver, default]
04:34:38,090 INFO  [com.westernacher.wps.alfresco.transformation.client.ConnectionTester] [localhost-startStop-1] The connection to the Transformation Server has been established.
04:34:38,106 INFO  [com.westernacher.wps.alfresco.transformation.client.ConnectionTester] [localhost-startStop-1] The Transformation Server version is 1.4.1
04:34:38,106 INFO  [org.alfresco.repo.management.subsystems.ChildApplicationContextFactory] [localhost-startStop-1] Startup of 'transformationserver' subsystem, ID: [transformationserver, default] complete
04:34:39,200 INFO  [com.westernacher.wps.alfresco.transformation.client.LicenseVerifierImpl] [DefaultScheduler_Worker-9] Successfully validated Transformation Server license (valid until Mar 24, 2017 7:00:00 PM)
```

As with the internal transformer section above, any type that should be auto-transformed should have the `tsg:renditioned` aspect set as mandatory.

## Documentum
No updates to HPI or OpenContent are necessary.  

1. Install DTS or ADTS
1. Configure (A)DTS to automatically rendition your desired formats to PDF