# Structure 结构
* **Html**    
$("**HtmlElement**").**DOM**("**SomethingChangeAboutThisKey**");      
$("#**ElementId**");
$("#**ParentHtmlId** **ChildrenHtmlElement**");     
  DOM前ID和ELement之间为space的这种情况，id为母系ID的其下所有的子系/孙系...的全部该Element都包括在内    
$("#**ParentHtmlId** > **ChildrenHtmlElement**");    
   DOM前ID和ELement之间为空格>空格这种情况，id为母系ID下的，只有子系Element起作用，孙系或祖孙系以下的不起作用  
$(".**ClassName**,#**ElementID**")    
   这里可同时选中Class为“classname”的和Id为“elementID”的Element，两个Element之间用‘，’隔开 
$("#**ParentHtmlId** **ChildrenHtmlElement**:first");    
   这里只选中ID为 “ParentHtmlId”的第一个子系Element     
$("#**ParentHtmlId** **ChildrenHtmlElement**:last");    
   这里只选中ID为 “ParentHtmlId”的最后一个子系Element     
$("#**ParentHtmlId** **ChildrenHtmlElement**:odd");    
   这里只选中ID为 “ParentHtmlId”的中间的子系Element   
$("#**ParentHtmlId** **ChildrenHtmlElement**:even");    
   这里只选中ID为 “ParentHtmlId”的位置在“0,2,4,6,...."的子系Element   

* ** Traversal 捷径**    
  _ more code， but more faster_    
$("#**ParentHtmlId** **ChildrenHtmlElement**");     
->  
$("#**ParentHtmlId**").find("**ChildrenHtmlElement**");   
  
$("**ChildrenHtmlElement**:last");     
->    
$("**ChildrenHtmlElement**".last(); 

* **Javascript**    
$(**document**).**ready**(function(){<**code**>});    
    

# Dom List jQuery词表
* **$** 可代替jQuery，位于句首表示此句为jQuery的function
* **text** 把该HtmlElement的显示的文字text改成后面的内容
* **ready** will only run this code