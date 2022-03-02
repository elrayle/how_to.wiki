### How to include link to attachment on another page?

Linking to Attachments (Confluence Documentation)

 
### Search for all pages I created

In search box: `creatorName:elr37`


### Use of Progress Bars
This requires the pages that have the progress bar to be defined first.  There are better ways to do this now with GitHub tools.
```
{HTML}
<!--
{include:~elr37:progress_bar_5pct}
{include:~elr37:progress_bar_30pct}
{include:~elr37:progress_bar_50pct}
{include:~elr37:progress_bar_75pct}
{include:~elr37:progress_bar_85pct}
{include:~elr37:progress_bar_95pct}
{include:~elr37:progress_bar_100pct}
-->
{HTML}
```
 

| Progress | Description |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/6855473/156258847-8992cbcb-4f36-452d-9d72-e24f4ae1536f.png) | 5% complete |
| ![image](https://user-images.githubusercontent.com/6855473/156258871-989fa2ba-9102-4d91-a426-1f8a73c6d770.png) | 30% complete |
| ![image](https://user-images.githubusercontent.com/6855473/156258897-1dc1ef57-244e-485d-ad41-166481f71dd4.png) | 50% complete |
| ![image](https://user-images.githubusercontent.com/6855473/156258930-6ffa6370-7a42-43c9-9595-644560753690.png) | 75% complete |
| ![image](https://user-images.githubusercontent.com/6855473/156258979-d786fdef-a88a-4fd3-a462-80a952d52469.png) | 85% complete |
| ![image](https://user-images.githubusercontent.com/6855473/156259015-a3c69f25-9d63-463e-b32b-0e1a97f328dc.png) | 95% complete |
| ![image](https://user-images.githubusercontent.com/6855473/156259043-0b9fd04d-a363-4800-9cdb-9ee391c6011f.png) | 100% complete |


| Progress | Description |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/6855473/156259524-7f5300e4-0ce7-4edd-8419-ce55a4229910.png) | Complete |
| ![image](https://user-images.githubusercontent.com/6855473/156259609-38cd8b7e-5ad9-4d63-8e66-b8d260dc36da.png) | Complete Inactive |
| ![image](https://user-images.githubusercontent.com/6855473/156259648-72d370fe-9c94-4f7a-855c-61a7945391b1.png) | In Progress |
| ![image](https://user-images.githubusercontent.com/6855473/156259671-c57ed840-e610-45f2-bda2-6ea3ac1ab082.png) | Has Issue |
| ![image](https://user-images.githubusercontent.com/6855473/156259746-533d890c-d145-4c87-9ba2-063b62a0813a.png) | Not Started |
| ![image](https://user-images.githubusercontent.com/6855473/156259721-85266a94-ca1d-41aa-a8d9-6bab12a63e41.png) | Not Supported |


Common Legend/TOC usage at top of page:
```
{section}
{column:width=250px}
{include:~elr37:Status Legend}
{HTML}
<!--
{include:~elr37:Status - Complete}
{include:~elr37:Status - Complete Inactive}
{include:~elr37:Status - In Progress}
{include:~elr37:Status - Has Issue}
{include:~elr37:Status - Not Started}
{include:~elr37:Status - Not Supported}
-->
{HTML}
{column}
{column}
*Table of Contents*

{toc}
{column}
```
 


_NOTE: Don't include a space between HTML and } AND remove spaces from HTML comment tags <!-- and -->. The includes at this point are to make it easier to access the images for use on the page to mark status._

 

### Example Table with colspan secondary headers

How to...

Add this include to the page that will use secondary headers...
```
{include:~elr37:CSS Extensions}
```
 

Set up secondary headers in table with...
``
|| Status || project.xml Phase || project.xml Step {HTML} </tr>
<tr><td class='confluenceTd level1Td' colspan='3'>Common Workflow</td>
 {HTML} ||
| DONE | READ | 1 | 
| DONE | WRITE | 1 {HTML} </tr>
<tr><td class='confluenceTd level1Td' colspan='3'>Hand BrowseWorkflow</td>
 {HTML} |
| DONE | READ | 1 | 
| DONE | WRITE | 1 |
```

_NOTE: Don't include a space between HTML and }._



### Example Table secondary headers without colspan

How to...

* Add this include to the page that will use secondary headers...
```
{include:~elr37:CSS Extensions}
```
* Set up secondary headers in table with...
```
  </tr>
  <tr>
    <td class='confluenceTd level2Td'>Easy</td>
    <td class='confluenceTd level2Td'>Pulse</td>
    <td class='confluenceTd level2Td'></td>
    <td class='confluenceTd level2Td'>Broad Band Spike</td>
    <td class='confluenceTd level2Td'>Narrow Time Interval</td>
    <td class='confluenceTd level2Td'></td>
    <td class='confluenceTd level2Td'></td>
  </tr>
```


### How to add formatting with HTML tags inside a code block?

You can't with
```
{code}
```
macro.

But you can by using the following syntax...
```
{panel:borderColor=#333333|borderStyle=dashed|bgColor=white}{html}<pre>normal code
  <b><font color="red">highlighted code</font></b>
more normal code
</pre>{html}{panel}
```

Which produces...

![image](https://user-images.githubusercontent.com/6855473/156260389-e9e3fa80-b0f9-4c8c-8adc-5f2e93f53fe7.png)



### How to add a header to all pages in a space?

With space admin privileges, but without site admin privileges...

* LHS menu -> bottom -> Space tools -> Look and Feel -> Stylesheet
```
#main-content {
    padding-top: 25px;
    background-image: url("http://my.image.com");
    background-repeat: no-repeat;
}
```




 

 

 

 