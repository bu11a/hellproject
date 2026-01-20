[index8.html](https://github.com/user-attachments/files/24728431/index8.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CSS Flex, Grid и Псевдоклассы</title>
<link rel="stylesheet" href="styles8.css">
</head>
<body>


<h2>1. Flexbox</h2>
<div class="flex-row">
<div class="block">Блок 1</div>
<div class="block flex-grow">Блок 2 (flex-grow)</div>
<div class="block">Блок 3</div>
</div>
<br>
<div class="flex-row">
<div class="flex-fixed">Левый (200px)</div>
<div class="flex-auto">Правый (остальное место)</div>
</div>


<h2>2. Псевдоклассы</h2>
<button>Наведите на меня</button>
<br><br>
<input type="text" placeholder="Фокус на меня">


<h2>3. Grid</h2>
<div class="grid-2x2">
<div class="item">Элемент 1</div>
<div class="item">Элемент 2</div>
<div class="item span-2">Элемент на 2 колонки</div>
<div class="item">Элемент 4</div>
</div>


</body>
</html>




css


[styles8.css](https://github.com/user-attachments/files/24728436/styles8.css)

.flex-row {
display: flex;
gap: 10px;
}
.flex-row .block {
background: #004d99;
color: white;
padding: 20px;
text-align: center;
}
.flex-grow {
flex-grow: 1;
}
.flex-fixed {
width: 200px;
background: #0066cc;
}
.flex-auto {
flex: 1;
background: #0099ff;
}

button {
padding: 10px 20px;
background: #004d99;
color: white;
border: none;
border-radius: 5px;
cursor: pointer;
}
button:hover {
background: #0066cc;
}

input {
padding: 10px;
border: 1px solid #ccc;
border-radius: 5px;
}
input:focus {
border: 2px solid #004d99;
outline: none;
}

.grid-2x2 {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 10px;
}
.grid-2x2 .item {
background: #004d99;
color: white;
padding: 20px;
text-align: center;
}
.grid-2x2 .span-2 {
grid-column: span 2;
}
