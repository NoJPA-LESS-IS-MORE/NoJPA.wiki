## General project structure

//TODO
Business PDF about [NoJPA](http://www.less-is-more.dk/nojpa2014.pdf)

## Maven dependencies
In order to use NoJPA simply add these dependencies to your `pom.xml` file:
```xml
        <!-- nojpa -->
        <dependency>
            <groupId>nojpa</groupId>
            <artifactId>nojpa_orm</artifactId>
            <version>0.1-SNAPSHOT</version>
            <exclusions>
                <exclusion>
                    <groupId>org.apache.solr</groupId>
                    <artifactId>solr-solrj</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>org.apache.solr</groupId>
                    <artifactId>solr-core</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>nojpa</groupId>
            <artifactId>nojpa_spring</artifactId>
            <version>0.1-SNAPSHOT</version>
            <exclusions>
                <exclusion>
                    <groupId>org.apache.solr</groupId>
                    <artifactId>solr-solrj</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>org.apache.solr</groupId>
                    <artifactId>solr-core</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
```
```xml
        <repository>
            <id>nojpaRepository</id>
            <name>NoJPA repository</name>
            <url>http://maven.less-is-more.dk</url>
            <snapshots><enabled>true</enabled></snapshots>
        </repository>
```

## Solr configuration

//TODO

## Getting Started
 
//TODO

######  - How to create a ModelObject

To create a ModelObject, you simply create an interface which extends `ModelObjectInterface`.   Afterwards you create getters and setters for all the fields you want. Make sure to follow standard Java naming convention. Every time a ModelObject gets created it will get two fields automatically: `objectID`(String) and `creationDate`(Calendar).  
The example below will result in the creation of a ModelObject with the the fields: `name`, `lastName`, `address`, `objectID`, `creationDate`.  
``` Java
public interface User extends ModelObjectInterface {

    @SearchField
    String getName();
    void setName(String name);

    @SearchField
    User getLastName();
    void setLastName(String lastName);

    @SearchField
    User getAddress();
    void setAddress(String address);

}
```
**Allowed types** inside a ModelObject are `String`, `Enum`, `long`, `double`, `float`, `int` and their respective arrays`[]`.

######  - How to create the database
######  - How to alter the database, when running in production
######  - How to save a ModelObject to a SQL and NoSQL database

Saving (and Updating) in NoJPA is pretty straightforward. Simply use a static method call.  
- To save in a SQL database: `ModelObjectService.save(modelObject);`  
- To save in a NoSQL database: `ModelObjectSearchService.put(modelObject);`  
So you could use a method like this to save changes to your model objects:  
```Java
    private void save(User user) {
        ModelObjectService.save(user);
        ModelObjectSearchService.put(user);
    }
```

######  - How search in a SQL - database

First of all you need to "mock" the ModelObject class of the table you want to search in:  
`User mUser = MQL.mock(User.class);`  
Afterwards you write the query. The simplest query to find a user by name would look like this:  
`MQL.select(mUser).where(mUser.getName(), MQL.Comp.EQUAL, "Bob")`  
This query is pretty self-explanatory. You `.select` from the `user` table, and use the `.where` to write your constraint, to get only user with the name Bob. And finally with `.getList()` you specify that you want to receive a list of users.  

**Query finishers**
You **must** finish your query chain with one of these methods:  
-`.getList()` Returns a list of your ModelObjects.  
-`.getFirst()` Returns the first hit, useful if you expect to have an unique entry or always want to get the newest entry (default sorting by `creationDate`).  
-`.getArray()` Returns an array of your ModelObjects.  
-`.getSum(long mock)`  
-`.getCount()`  
-`.getMax()`  
-`.getLimitResultSet()`  
-`.getSelectSQLStatement()`  

######  - How search in a NoSQL - database

## NoJPA Annotations 

//TODO

- @Column   
This annotation will change the default length of a column. (**Default = 32 chars**)  
Simply write how many chars would you like the column to store:  
`@Column(length = 20000)`  
This annotation is placed inside your model object interface  
```Java
public interface User extends ModelObjectInterface {
    @SearchField
    @Column(length = 20000)
    String getDescription();
    void setDescription(String description);
}
```
- @DbStrip
- @UrlLocator
- @UrlPrinter 
- @Pre/PostLifenessListeners
- @Pre/PostMethodListeners

## Project Samples

//TODO

##### Simple Address-book

//TODO
##### Complex Address-book

//TODO

## TOP 5 Coolest features

//TODO

## JSONMapper

//TODO

## The future and history of NoJPA
 - Why is it interfaces
 - 




