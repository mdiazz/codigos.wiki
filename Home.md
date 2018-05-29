<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Arrays</h2>

<p id="demo"></p>
<p id="data"></p>


<ul id="myList">

</ul>


<script>
var data = [];
var dataArray=[];

data=["hola","mario"];
dataArray[0]=data;

data=["hola2","mario2"];
dataArray[1]=data;

// document ready
(function() {

var i;
for (i = 0; i < dataArray.length; i++) { 
    var text = dataArray[i];
	lista("indice:"+i +": "+text)
    console.log("text:"+text);
    
    if(dataArray[i][0]=="hola2")
    {
    	console.log("igual a hola2");
        deleteRow(i);
    }
 }
 
//document.getElementById("demo").innerHTML = dataArray;

})();


function lista(text){
	var node = document.createElement("LI");
    var textnode = document.createTextNode(text);
    node.appendChild(textnode);
    document.getElementById("myList").appendChild(node);
}

function deleteRow(indice) {
	console.log("borrar indice:"+indice);	   
	delete dataArray[indice];
    
    lista("se borro indice:"+indice);
}


</script>

</body>
</html>


