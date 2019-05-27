## Stories

#### S010  
When **I don't know a particular WORD**,   
I want to **get a (detailed) explanation/definition about it**,  
so I can **see/know/? what it means**    

Covered by: F011 + F020 + F030 + F050


#### S011  
When **I don't know a particular PHRASE/IDIOM**,  
I want to **get a (detailed) explanation/definition about it**,  
so I can **see/know/? what it means**  

Covered by: F012 + F020 + F030 + F050


#### S020  
When **I don't know how to write a particular word**,  
I want to **see suggested words similar to what I'm typing**,  
so I can **find a word I do need**  

Covered by: (F011, F012) + F050


#### S030  
When **I'm all set with a word I'm interested in**,  
I want to **get various definitions for it**,  
so I can **widen my knowledge even further**   

Covered by: F30 + F070


#### S031  
When **I'm not particularly happy with the results from dictionaries I have enabled (by default)**,  
I want to **opt in or out for new dictionaries**,  
so I can **adjust my result up to my needs and preferences**   

Covered by: F70


#### S032  
When **I'm previewing a definition of a word or phrase and I don't know**,  
I want to **jump to another definition of a particular word right away**,  
so I can **effortlessly navigate thought the words without typing them over and over again**   

Covered by: F30 + F031


#### S040  
When **I've copied something to clipboard**,  
I want to **use the contents of clipboard**,  
so I can **see/know/? what it means**   

Covered by: (F011, F012) + F060


#### S050  
When **I've encountered a word somewhere in a text**,  
I want to **get a (detailed) explanation/definition about it**,   
so I can **see/know/? what it means without re-typing it in Dictionary**  

Covered by: F080 + (F011, F012)


#### S9000  
When **I've opened a web page in the Dictionary app**, like in a reader mode,  
I want to **click on any word/phrase**,  
so I can **see/know/? what it means directly in the Dictionary app with no effort of switching between other apps and Dictionary**  

Covered by:

---

## Features derived from stories
- F011 - User can type a word to find  
Based on: S010 

- F012 - User can type a phrase/idiom to find  
Based on: S011  

- F020 - User can select a definition to preview among a few suggested  
Based on: S030 

- F030 - User can preview a definition  
Based on: S010, S011, S030, S031, S032, 

- F031 - User can click on most of the words within a definition to jump to another definition  
Based on: S032   

- F040 - User can see his past searches (history)  
Based on:  NO STORY YET

- F050 - User can see suggested words from autocomplete  
Based on: S020  

- F060 - User can use/paste a word from a clipboard  
Based on: S040  

- F070 - User can choose which dictionaries to use from those which are supported  
Based on: S031  

- F080 – Outside of the app - User can select a word anywhere and by 'Share -> Dictionary' get a definition a word word.  
Based on: S050  

---

## Supported dictionaries
Offline:
- Apple Embedded Dictionaries enabled within iOS  
_Note: Does support only words, not phrases_

Online:
- Thesaurus
- UrbanDictionary
- Wikipedia
- ...

---

## Ideas
- View more definitions from a definition (each word, ideally, should be clickable)
– Various dictionaries (UrbanDictionary, Oxford, Huyoxford, etc.)
- Synonyms, antonyms, etc.
- Favourites
- Random word
- Dictation  
_I know, that this can be achieved via keyboard with the dictation enabled_

---

@kisileno: the good question here, after outlining some of the stories is why this app is better then just using Safari?
- The app will work in offline mode which leads to less lags and more consistency.
- The app keeps track of searched items.

---

**When ___ , I want to ___ , So I can ___**

Job stories: https://jtbd.info/replacing-the-user-story-with-the-job-story-af7cdee10c27