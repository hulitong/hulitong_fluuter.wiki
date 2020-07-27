# <center>Flutter 学习Material基础组件</center>

## BottomNavigationBar----底部导航条
BottomNavigationBar必须配合Scaffold使用
```
int _selectedIndex = 0;
void _onItemTapped(int index){
  setSate((){
   _selectedIndex = index;
  });
}
@override
Widgit build(BuildContent content){
  return Scaffold(
    bottomNavigationBar:BottomNavigationBar(
      items: const <bottomNavigationBarItem>[
         bottomNavigationBarItem(
          icon:Icon(Icon.home),
          title:Text('首页')
         ),
         bottomNavigationBarItem(
          icon:Icon(Icon.hot),
          title:Text('热搜')
         ),
         bottomNavigationBarItem(
          icon:Icon(Icon.cate),
          title:Text('分类')
         ),
         bottomNavigationBarItem(
          icon:Icon(Icon.user),
          title:Text('我')
         )
      ],
      currentIndex:_selectedIndex,
      selectedItemColor:Colors.amber[800],
      ontap:_onItemTapped
    )
  );
}
```
