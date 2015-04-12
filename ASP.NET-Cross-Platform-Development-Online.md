## ASP.NET Cross Platform Development Online

### 1. Login an Online IDE Platform

     for example https://koding.com/

### 2. Get Your System Ready

Open terminal input
```
 sudo service apache2 stop
 sudo apt-get update
 sudo apt-get install mono-xsp4 
 git clone https://github.com/iboxdb/aspnet-cross-platform-db.git 
 cd aspnet-cross-platform-db
 sudo xsp4 --port 80
```
P1 P2

### 3. Hello World
  1 Add new file 'MyModule.cs'

P3

  2 Write following code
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
P4

3 Open url  *.koding.io/hw

P5

### 4. Using Database and Json
1 Open App_Code/Bootstrapper.cs, add one line for creating a table
```
 config.EnsureTable("MyTable", new Dictionary<string, object> { { "ID", 0L } });
```
P6

2 Add following code to MyModule.cs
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
P9

3 Use '*.koding.io/insert' to insert record and use '*.koding.io/select' to check the total from DB

P8
 
### 5. Where the Data are Stored

Inside 'Site/App_Data'


Components Detail:

[iBoxDB](http://www.iboxdb.com/)

[Nancy](http://nancyfx.org/)

[Bootstrap](http://getbootstrap.com/)


to be continued