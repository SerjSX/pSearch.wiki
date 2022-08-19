Welcome to the pSearch wiki!

Here I will explain the concept and what each information is in the JSON "sites_json" in the Python file. The program will act according to the information put in it. Here are the contents:

`    {`<br>
        `"id": " ",`<br>
        `"name": " ",`<br>
        `"link": " ",`<br>
        `"slink": " ",`<br>
        `"skey1": " ",`<br>
        `"skey2": " ",`<br>
        `"skey3": " ",`<br>
        `"type": [" "]`<br>
    `}`<br>

(with spaces accordingly.)

1. "id": here you will input the number of the software according to the previous one.
2. "name": here you will input the software's name.
3. "link": here you will put the default URL of the website.
4. "slink": here you will put the search URL of the website.
5. "skey1": here you will put the type that you want the program to search for in the website. Such as div, a, or h1.
6. "skey2": here you will put the class/id/href (included within the skey1), whichever you want the program to search for. Such as class.
7. "skey3": here you will put the name/string that you expect skey2 to have inside. 
8. "type": here you will put the type of the software. Types available: software, game, android, movies (meaning both software and game are provided by the site). You can put several in [] separated by comma, for example: ["android", "game", "software"]

skey2 and skey3 can be placed as "null" if you want to add special conditions for them, or if you just put "a" in skey1.

