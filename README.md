
# opgave 11 - playlist 

dette er et program, tager en playliste i en fi, og skriver den i ny rækkefølge i en ny fil. den sætter samtidig en ny sang i "kø" i den nye list



alt kode som jeg har skrevet directe er skrevet mellem **//start** og **//slut**
og så vidt muligt isoleret fra resten af koden, 

****har lavet nogle ændringer til koden som var opgivet da ting som nulltpr ikker direkte c kode men c++ og derfor er dette ændret fra nulltpr til NULL for at få det til at virke med c compiler****





## reemove_lines_if_exists
denne funktion. bruges til at sortere ud i listen, så vis der er en ny linje bliver den sletttet, dette gør at vi kun for den "data" som er på den linje vi gerne vil have. og den fjerner linjer så vi får en pænere liste uden mellemrum.

hvis liste sådan ud
:

---------------------------------------------------


Bad Guy – Billie Eilish 👽
Bohemian Rhapsody - Queen 🎤



(mellemrum)



Billie Jean – Michael Jackson 🕺
Rolling in the Deep – Adele 🌊



Smells Like Teen Spirit – Nirvana 🤘


-------------------------------------------------



ville den fjeren linjer mellem hver "data" eller fjerne linejr som ikke indeholder "en sang" 
og skrive dem ind i en liste og retunere line som er listen af "sange"









## reemove_lines_if_exists
denne funktion. bruges til at sortere ud i listen, så vis der er en ny linje bliver den sletttet, dette gør at vi kun for den "data" som er på den linje vi gerne vil have. og den fjerner linjer så vi får en pænere liste uden mellemrum.

hvis liste sådan ud
:

---------------------------------------------------


Bad Guy – Billie Eilish 👽
Bohemian Rhapsody - Queen 🎤



(mellemrum)



Billie Jean – Michael Jackson 🕺
Rolling in the Deep – Adele 🌊



Smells Like Teen Spirit – Nirvana 🤘


-------------------------------------------------



ville den fjeren linjer mellem hver "data" eller fjerne linejr som ikke indeholder "en sang" 
og skrive dem ind i en liste og retunere line som er listen af "sange"









## load file

her loader vi vores fil som vi længere oppe har sat med 

**define PLAYLIST_IN_PATH "playlist.txt"**  . altså sagt at dette er den fil den skal bruge
ved at bruge ***FILE *f = fopen(filename, "r");*** åbner vi filen i read mode

efter er der lavet et if statement, som skal sikre at den slukker programet, så fremt at filen ikke kan åbne eller ikke eksistere




## save file
her gemmer  vi vores fil som vi længere oppe har sat med 

**define PLAYLIST_OUT_PATH "playlist-out.txt"**  . 

ved at bruge ***FILE *f = fopen(filename, "w");*** åbner vi filen i write mode

her åbner vi filen, så vi kan skrive til den, efter er der lavet en fjel sikring som sikre at programet skal stoppe, hvis filen ikke finde / ikke kan åbnes, her skriver den ud terminalen, at den ikke kan åbne åbne


efter beder vi den om at skrive data til filen, så længe current har en værdig

