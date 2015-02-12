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

## Examples
 
//TODO

  - How to create a ModelObject (what is allowed on a ModelObject)
  - How to create the database
  - How to alter the database, when running in production
  - How to save a ModelObject to SQL and NoSQL database
  - How read from a SQL - database
  - How search in a SQL - database
  - How search in a NoSQL - database

## NoJPA Annotations 

//TODO

- @Column 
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




