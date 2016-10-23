**Project description:**

Create a system for language school lectures management. Each lecture can take place in a given day and time, and is related to some course. The course is defined by its (unique) name, language and proficiency level. However, each lecture will be independent. That means that each lecture can have different topic, it can be given by different lecturer and arbitrary number of students can enroll in it. Each lecturer will have name, surname, and record of taught languages. In addition, the lecturer will have indication that he/she is a native speaker.

**Class diagram with entities:**

Attribute id has only getter, but all other attributes has setters and getters. To avoid complexity it's not shown in our class diagram, but consider like it is.
![](https://github.com/SedaQ/language-school/blob/master/wiki/ClassDiagramEntity.png)


**Use Case diagram**
![](https://github.com/SedaQ/language-school/blob/master/wiki/JavaEE_UseCase.png)

**Dělba práce:**

**Milestone 1:**
* Pavel - create entity Course + DAO + DAOImpl-> tests - LecturerDao & LanguageDao (all CRUD methods must be covered by testing)
* Lukáš - create entity Lecturer & Language + DAO + DAOImpl -> tests - CourseDao
* Matúš - create entity Student + DAO + DAOImpl -> tests - LectureDao
* Marek - create entity Lecture + DAO + DAOImpl -> tests - StudentDao
* Testy pro jednotlivé entity si dělá každý sám svoje

**do 23.10.** -> vytvoření všech entit a DAO interfaces a DAO implementací interface

23.10. - 19:00 (může být přizpůsobeno) call na skype, check implementace a merge na master branch, Dodělat Use Case diagram

**23.10. - 29.10.** -> vytvoření všech testů (mvn clean install musí fungovat)

29.10. - 19:00 (může být přizpůsobeno) -> check všech testů úpravy musí být do 30.10. - 16:00 (mvn clean install musí fungovat)

**Otázky:**
* Jak správně loggovat v Parent module projektu
* 4 Entity.. (Může být 5? či víc)
* Nezávislost Lecture (nezávislost od kurzu? nebo může mít student zapsaný kurz a podle toho dostane lekce)

**Poznámky:**
* Entita "Lecturer" má field "record : List\<Language\>". Opravit na "listOfLanguages: List\<Language\>".
* Kolize mezi Course.ProficiencyLevel a Language.CefrLevel

**upravit**

Class diagram: cefrLevel a proficiencyLevel na enum misto Stringu a pridat do Studenta surname

Use Case diagram: Rename Anonymous user to UnAuthenticated


