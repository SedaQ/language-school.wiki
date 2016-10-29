**Class diagram with entities:**

Attribute id has only getter, but all other attributes has setters and getters. To avoid complexity it's not shown in our class diagram, but consider like it is.
![](https://github.com/SedaQ/language-school/blob/master/wiki/ClassDiagramEntity.png)


**Use Case diagram**
![](https://github.com/SedaQ/language-school/blob/master/wiki/JavaEE_UseCase.png)

**Dělba práce, časové harmonogramy, poznámky a otázky:**

**Milestone 1:**
* Pavel - create entity Course + DAO + DAOImpl-> tests - LecturerDao & LanguageDao (all CRUD methods must be covered by testing)
* Lukáš - create entity Lecturer & Language + DAO + DAOImpl -> tests - CourseDao
* Matúš - create entity Student + DAO + DAOImpl -> tests - LectureDao
* Marek - create entity Lecture + DAO + DAOImpl -> tests - StudentDao
* Testy pro jednotlivé entity si dělá každý sám svoje

**Časový plán pro 1. milestone**
* do 23.10. -> vytvoření všech entit a DAO interfaces a DAO implementací interface
* 23.10. - 19:00 (může být přizpůsobeno) call na skype, check implementace a merge na master branch, Dodělat Use Case diagram
* 23.10. - 30.10. -> vytvoření všech testů (mvn clean install musí fungovat)
* 30.10. - 19:00 (může být přizpůsobeno) -> check všech testů úpravy musí být do 31.10. - 16:00 (mvn clean install musí fungovat)

**Otázky k review prvního milestonu 30.10. - 19:00**
* jaká je konvence při anotaci @Column - je vhodné i uvádět, i když nenastavuji žádné další parametry?
* konvence pro column budeme pojmenovávat např, když máme firstName kolonku přejmenujeme na @Column(name = "first_name") ?? jako bychom to dělali pravděpodobně při návrhu DB
* konvence pojmenovávání tabulek v databázi - měly by tabulky být lowercase ? a pak by se použil pro jednotlivé entity anotace @Table(name = "xyz") [article about conventions] (http://www.vertabelo.com/blog/technical-articles/naming-conventions-in-database-modeling)


**Otázky na cvičícího:**
* Jak správně loggovat v Parent module projektu
* 4 Entity.. (Může být 5? či víc)
* Nezávislost Lecture (nezávislost od kurzu? nebo může mít student zapsaný kurz a podle toho dostane lekce)
