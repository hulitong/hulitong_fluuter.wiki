# <center>Flutter 学习Material基础组件</center>

## BottomNavigationBar----底部导航条
BottomNavigationBar必须配合Scaffold使用
```
widgit build(BuildContent content){
  new Scaffold(
    bottomNavigationBar:BottomNavigationBar(
      items: const <bottomNavigationBarItem>{
         bottomNavigationBarItem(
          icon:Icon(Icon.home),
          title:Text('首页')
         )
      },
      currentIndex:_currentIndex,
      selectedItemColor:Colors.amber[800],
      ontap:_onItemTapped
    )
  );
}
```
