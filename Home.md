Button List (Open List)

Button List is a list of buttons to select multiple options. It’s an alternative to list box.  Its buttons will be generated using button list (Open List) Plugin. Button list plugin will take care of everything. For generating button list you just have to call method. To retrieve selected values, you just call method. You can get selected ids and selected items text.

 
How to Generate Button List?
Place div element wherever you want in html body like below.
<div id='div-ms-open-list-list-skills'></div>
bind the data using JavaScript as below. 
You just have to call OpenList (Data, maxselectable, alignment) method to the above div id.
Data: select options Json data with Text and Value properties
Maxselectable: how many buttons maximum you can select. by default it is 0, o means no limit . you can select how many you want.
Alignment: How the buttons should align, whether it is 'horizontal', ‘vertical’

Sample Code:
 $('#div-ms-open-list-list-skills').OpenList(data, 0, 'horizontal');

  $(document).ready(function () {
            var skillsdata = [
                   { Text: "C#.Net", Value: 1 }
                   , { Text: "ASP.Net", Value: 2 }
                   , { Text: "ASP.Net MVC", Value: 3 }
                   , { Text: ".Net", Value: 4 }
                   , { Text: "Angular JS", Value: 5 }
                   , { Text: "Angular JS", Value: 6 }
                   , { Text: "Design Patterns", Value: 7 }
                   , { Text: "UI Development", Value: 8 }
                   , { Text: "CSS", Value: 9 }
                   , { Text: "CSS3", Value: 10 }
                   , { Text: "HTML", Value: 11 }
                   , { Text: "ASP.Net Core", Value: 13 }
            ];
            $('#div-ms-open-list-list-skills').OpenList(skillsdata, 0, 'horizontal');
        });

How to retrieve values?

To retrieve selected items ids you just have to call GetOpenListValues() with div id selector like below.
var data = $('#div-ms-open-list-list-skills').GetOpenListValues();
To retrieve selected items texts you just have to call GetOpenListTexts() with div id selector like below.
var data = $('#div-ms-open-list-list-skills').GetOpenListTexts();

How to set values?

To set selected buttons you just have to call SetOpenListValues(selecteditemsArray) with div id selector like below.
selecteditemsArray: it is an array of ids
$('#div-ms-open-list-list-skills').SetOpenListValues (idsarray);

Sample Code:

var ids= ’1,2,3,4,5’;
var idsarray = ids.split(',');
var data = $('#div-ms-open-list-list-skills').SetOpenListValues (idsarray);



