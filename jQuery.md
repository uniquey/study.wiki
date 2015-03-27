# Information 说明
 ## 倒装结构
  例子：`$(document).ready(function(){var price = $('<p>From ￥20000.00 two year</p>');$('h1').before(price);})`   
   这行代码相当于`$(document).ready(function(){$('h1').before($('<p>From ￥20000.00 two year</p>'))})`   
  ` $(document).ready(function(){});   JS前缀，在DOM上运行{}内的function`        
   `$('h1').before($('<p>From ￥20000.00 two year</p>'))`   此结构为jQuery语句，因此前面加$，后面的结构为倒装顺序，where .beofre （add what）【Add some nodes before where】   
    这个也可以写成正序的结构：`$(document).ready(function(){var price = $('<p>From ￥20000.00 two year</p>');$('h1').before(price);})`   
   这行代码相当于`$(document).ready(function(){var price = $('<p>From ￥20000.00 two year</p>');price.insertBefore($('h1'))})` 
   也就是$(document).ready(function(){$('<p>From ￥20000.00 two year</p>').insertBefore($('h1'))})     
   
 ## 多层叠加
`$(document).ready(function(){`
  `$('.btn:last').on('click',function(){`
    `$('h1').before($('<p>From ￥20000.00 two year</p>'))`
    `$('.btn:last').remove()` 
  `});`
`});`
   
 ## this用法
$(this).DOM(<element>)    
$(this).closest('.className').DOM<element>  

 ## 多DOM联用
$(this).closest('.className').find('#next').slideDown()

 ## 多条件同效果
 function **showTicket**(){
        $(this).closest('.container').find('.next').slideDown();
    }
$(document).ready(function(){
    $('.btn-success').on('click',**showTicket**);
    $('h1').on('mouseover',**showTicket**);
})
  
 ## 设值
var price = +$(this).closest('.lastClass').data('.className')
   【use + to convent the string to a number】
var quality = +$(this).val()

# Structure 结构
* **Html**    
$("<HtmlElement>").**DOM**("**SomethingChangeAboutThisKey**");  如`$("p").text("where to go");`      
$("#<ElementId>");  如`$(#"xxId")`    
$("#<ParentHtmlId> <ChildrenHtmlElement>");  如`$("#某ul的Id li"); `    
  DOM前ID和ELement之间为space的这种情况，id为母系ID的其下**所有的子系/孙系**...的全部**该Element**都包括在内    
$("#<ParentHtmlId> > <ChildrenHtmlElement>");   如`$("#xx ul的Id > li");`   
   DOM前ID和ELement之间为空格>空格这种情况，id为母系ID下的，**只有子系Element**起作用，孙系或祖孙系以下的不起作用  
$(".<ClassName>,#<ElementID>");    如`$(".container" , "#xxID")`;    
   这里可同时选中Class为“classname”的和Id为“elementID”的Element，**两个Element**之间用‘，’隔开 
$("#<ParentHtmlId> <ChildrenHtmlElement>:first");    如`$("#某ul的ID li：first");`    
   这里只选中ID为 “ParentHtmlId”的**第一个子系Element**     
$("#<ParentHtmlId> <ChildrenHtmlElement>:last");    如`$("#某ul的ID li：last");`    
   这里只选中ID为 “ParentHtmlId”的**最后一个子系Element**     
$("#<ParentHtmlId> <ChildrenHtmlElement>:odd");    如`$("#某ul的ID li：odd");`     
   这里只选中ID为 “ParentHtmlId”的**中间的子系Element **  
$("#<ParentHtmlId> <ChildrenHtmlElement>:even");    如`$("#某ul的ID li：even");`    
   这里只选中ID为 “ParentHtmlId”的位置在“0,2,4,6,...."的子系Element   

* ** Traversal 捷径**    
  _ more code， but more faster_    
`$("#**ParentHtmlId** **ChildrenHtmlElement**");` ->      
`$("#**ParentHtmlId**").find("**ChildrenHtmlElement**");`    如 `$("#某ul的Id").find("li");`           
`$("**HtmlElement**:last");`  ->         
`$("**HtmlElement**").last();`     如 `$("li").last();`            
`$("**HtmlElement**").first().next();`    如 `$("li").first().next();`     
第二个li     
`$("**HtmlElement**").first().parent();`    如 `$("li").first().parent();`     
此Element的母系element    
`$("#**ParentHtmlID**").children("**ChildrenHtmlElement**");`    如 `$("#某ul的ID").children("li" );`     
此母系ID的子系element（只有子系，没有更下面的）    
.children()与.find()的差别是，find是其下全部的子系/孙系...，children是only selects direct children    

* **Javascript**    
$(**document**).**ready**(function(){<**code**>});    
  如`$(**document**).**ready**(function(){var price = $('<p>from 399.99<p>');$('.**ClassName**').before(price);});`   `
 

    

# Dom List jQuery词表
* **$** 可代替jQuery，位于句首表示此句为jQuery的function
* **text** 把该HtmlElement的显示的文字text改成后面的内容
* **ready** will only run this code，run when the DOM is ready格式：`.ready(<element>)`     
* **on**  runs when the event happens ，格式：`.on(<event>,<event handler>)`  ,例子：`$('button').on('click',function(){})`;    

>location位置  
* **closest** 格式：$(this).closest('.className').DOM<element>  ,离this最近的指定class

> ways to add some nodes to the DOM  
* **append**    add the element to the bottom of the class ，在这个class下面最后一个位置加上这个element（在该class内）；格式：`$('.**ClassName**').append(<element>)`    
* **appendTo**    跟append一个意思，结构不一样；格式：`<element>.appendTo($('.<ClassName>'))`  
* **prepend**    add the element to the top of the class ，在这个class下面第一个位置加上这个element（在该class内）；格式：`$('.**ClassName**').prepend(<element>)`    
* **prependTo**    跟prepend一个意思，结构不一样；格式：`<element>.prependTo($('.<ClassName>'))`   
* **after**    在该class后并列增加后面的element，格式：`$('.<ClassName>').after(<element>)`    
* **insertAfter**    跟after一个意思，结构不一样；格式：`<element>.insertAfter($('.<ClassName>'))`    
* **before**    在该class前并列增加后面的element，格式：`$('.<ClassName>').before(<element>)`    
* **insertBefore**    跟before一个意思，结构不一样；格式：`<element>.insertBefore($('.<ClassName>'))`    
    
> ways to remove some nodes to the DOM  
* **remove**  格式：`$('<element>').remove()` 

> ways to add or remove Class
 * **addClass**   格式：`$('<element>').addClass('className')`  
* **removeClass**   格式：`$('<element>').removeClass('className')`  
* **toggleClass**  条件达到时addclass，再次实现条件则remove 格式：`$('<element>').toggleClass('className')` 

> ways to add css
* **css**   格式：`$(<element).css('cssName':'cssData');``$(<element).css('cssName:cssData','cssName2:cssData2');`  
* **css**   Takes in a JavaScript object similar to the .css() methord, in the limited time .time可用数字代替毫秒数，也可用‘fast’，‘slow’表示   格式：`$(<element).animate({'cssName':'cssData'},time);``$(<element).animate({'cssName':'cssData'},'fast');`


> Object Methosd 
* **slideDown**  格式：`$('<element>').slideDown()`    
* **slideUp**  格式：   `$('<element>').slideUp()`    
* **slideToggle**  格式：  `$('<element>').slideToggle()`  
下面的fade与slide methods 相似  
* **fadeIn**  格式：  `$('<element>').fadeIn()`   
* **fadeOut**  格式：  `$('<element>').fadeOut()`   
* **fadeToggle**  fadeIn().comments on first click;fadeOut().comments on next click，格式：  `$('<element>').Toggle()`   

> 其他
* **alert**  alert不需要"$"符号，浏览器弹出提醒；格式：alert('Hello');  alert($('button'),length);   

> Mouse Event
* click 注意有时候：click event will"bubble up" to each parent node，可用此格式：$('.btn:last').on('click',function(**event**){event.preventDefault(); <ohterFunction>}；
* focusin
* mousedown
* mousemove
* mouseover
* mouseenter
* dbclick
* focusout
* mouseup
* mouseleave

> Keyboard Event
* keypress
* keydown
* keyup

> Form Event
* blur
* select
* change
* focus
* submit

http://api.jquery.com/category/events

# Web concole 网页试验