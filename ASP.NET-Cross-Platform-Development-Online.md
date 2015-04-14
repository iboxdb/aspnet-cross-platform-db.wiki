## ASP.NET Cross Platform Development Online

### 1. Login an Online IDE Platform

     for example https://koding.com/

### 2. Get Your System Ready

##### Open terminal and input
```
 sudo service apache2 stop
 sudo apt-get update
 sudo apt-get install mono-xsp4 
 git clone https://github.com/iboxdb/aspnet-cross-platform-db.git 
 cd aspnet-cross-platform-db
 sudo xsp4 --port 80
```
![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP1.png "Picture") 

![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP2.png "Picture")

### 3. Hello World
##### 1 Add new file 'MyModule.cs'

![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP3.png "Picture")

##### 2 Write following code Online
```
using Nancy;
using Nancy.ModelBinding;
using Nancy.Hosting.Aspnet;
using System;
using System.Collections.Generic;
using System.Collections;

public class MyModule : NancyModule
{
    public MyModule()
    {
        Get["/hw"] = parameters =>
        {
            return "Hello World!";
        };
     }
}
```
![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP4.png "Picture")

##### 3 Open '*.koding.io/hw'

![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP5.png "Picture")

### 4. Using Database and Json
##### 1 Open 'App_Code/Bootstrapper.cs', add one line for creating a table
```
 config.EnsureTable("MyTable", new Dictionary<string, object> { { "ID", 0L } });
```
![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP6.png "Picture")

##### 2 Add following code to MyModule.cs
```
Nancy.Json.JsonSettings.RetainCasing = true;
Get["/insert"] = parameters =>
{
    var o = new Dictionary<string, object>
    {
       { "ID" ,  MyDB.DB.NewId(0)} ,
       {"InsertTime" ,  DateTime.Now }
    };
    MyDB.DB.Insert("MyTable", o);
    return Response.AsJson(o);
};
Get["/select"] = parameters =>
{
    return Response.AsJson( MyDB.DB.Select("from MyTable") );
};
```
![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP9.png "Picture")

##### 3 Use '*.koding.io/insert' to insert record and use '*.koding.io/select' to check the total from DB

![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UP8.png "Picture")
 
### 5. Where the data are stored

##### DB inside 'Site/App_Data'

![](http://iboxdb.github.io/aspnet-cross-platform-db/images/UPA.png "Picture")


### 6. Push codes back to GIT repository

 git commit...,  git push... 


#####Components detail:

[iBoxDB](http://www.iboxdb.com/)

[Nancy](http://nancyfx.org/)

[Bootstrap](http://getbootstrap.com/)

 