# Работа с моделью
* [Как отобразить структуру модели?](#model_structure)
* [Как добраться до параметров изделия: Заказа, Наименования, Артикула?](#article_info)
* [Как назначить панели или блоку пользовательское свойство?](#set_user_property)

# Работа с панелями
* [Как назначит ориентацию текстуры панели?](#panel_texture)

# Работа с материалами в модели
* [Как получить список материалов в модели?](#model_materials)
* [Как назначить цвет материалу панели?](#material_setcolor)

---
# Работа с моделью
### <a name="model_structure">Как отобразить структуру модели?<a>
```javascript
function AddItems(List, Property) {
  for (var k = 0; k < List.Count; ++k) {
    Obj = List.Objects[k];
    var ObjProp = Property.NewGroup(Obj.Name);
    ObjProp.TagObject = Obj;
    ObjProp.OnActivate = function(Prop) { Model.Selected = Prop.TagObject; }
    if (Obj.List) {
        AddItems(Obj, ObjProp);
    }
  }
}
AddItems(Model, Action.Properties);
Action.Continue();  
```

### <a name="article_info">Как добраться до параметров изделия: Заказа, Наименования, Артикула?<a>
```javascript
with (Action.Control.Owner.Article) { 
  system.log('Заказ: '        + OrderName); 
  system.log('Наименование: ' + Name); 
  system.log('Артикул: '      + Code); 
};  
```

### <a name="set_user_property">Как назначить панели или блоку пользовательское свойство?<a>
```javascript
var Panel = AddPanel(200, 100);
Panel.UserProperty['Вес'] = 2300;
```

# Работа с панелями
### <a name="panel_texture">Как назначит ориентацию текстуры панели?<a>
```javascript
var Panel = AddPanel(200, 100);
Panel.TextureOrientation = TextureOrientation.Vertical
или Panel.TextureOrientation = TextureOrientation.Horizontal
```

---
# Работа с материалами в модели
### <a name="model_materials">Как получить список материалов в модели?<a>
```javascript
var Materials = Action.DS.MtList.Values.ToArray(); 
for (var k = 0; k < Materials.length; ++k) 
  if (Model.IsMaterialUse(Materials[k])) { 
    system.log(Materials[k].MaterialName); 
  }  
```

### <a name="material_setcolor">Как назначить цвет материалу панели?<a>
```javascript
function MakeColor(red, green, blue) {
  return red + green * 256 + blue * 65536;
}

var Material = AddPanel(200, 100).Material;
Material.ColorUse = true;
Material.Color = MakeColor(0, 0, 255);
```