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

**Milestone 2:**
* Do 12.11. každý udělá DTO, Service a Facade u své entity z persistence levelu (bez testů a bez složitější business logiky)
* 13.11. vytvoření složitější business logiky
* do 20.11. vytvoření všech testů (Facade každý na své třídy a Service domluvou na fb)

**Otázky k review prvního milestonu 30.10. - 19:00**
* jaká je konvence při anotaci @Column - je vhodné i uvádět, i když nenastavuji žádné další parametry?
* konvence pro column budeme pojmenovávat např, když máme firstName kolonku přejmenujeme na @Column(name = "first_name") ?? jako bychom to dělali pravděpodobně při návrhu DB
* konvence pojmenovávání tabulek v databázi - měly by tabulky být lowercase ? a pak by se použil pro jednotlivé entity anotace @Table(name = "xyz") [article about conventions] (http://www.vertabelo.com/blog/technical-articles/naming-conventions-in-database-modeling)


**Otázky na cvičícího:**
* Jak správně loggovat v Parent module projektu
* 4 Entity.. (Může být 5? či víc)
* Nezávislost Lecture (nezávislost od kurzu? nebo může mít student zapsaný kurz a podle toho dostane lekce)
