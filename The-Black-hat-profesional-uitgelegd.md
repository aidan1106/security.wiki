# Het idee:
ik wilde iets maken in mijn applicatie waardoor je jezelf kon uitdrukken ik ben uiteindelijk uitgekomen op profiel creëren met een profiel foto dit idee kwam ook vooral van de tips bij de opdracht (https://glaze-donut-5a5.notion.site/4-The-Black-Hat-Professional-6fbf4307f76042f0a59a153b383e454c) 

# Inplementatie:
ik zat nog steeds in mijn security bestand dus kan de database en andere dingen daar van nog gebruiken ik ben dus begonnen met een migratie aan te maken zodat er een tafel kwam waar ik dat de profiel foto in kon opslaan: <img width="1280" alt="image" src="https://github.com/aidan1106/security/assets/144107979/9417f73c-6e23-4362-ba2a-55aa5b06d022"> 

en zo ziet er uit in de database:
<img width="1280" alt="image" src="https://github.com/aidan1106/security/assets/144107979/a0289792-d96e-409e-af08-0e339049bb3f">

daarna heb nog een route toegevoegd in mijn web.php daarna heb ik een controller aangemaakt voor de update request met parameters voor wat er in mag:
<img width="1280" alt="image" src="https://github.com/aidan1106/security/assets/144107979/1618ed42-463d-4063-b62e-8a38cb4a10ff">

daarna heb ik de bestaande profile controller aangepast zodat je foto kon uploaden dat hij hem opslaat in storage:
<img width="1280" alt="image" src="https://github.com/aidan1106/security/assets/144107979/1918067b-b992-4bf4-add1-d86b6c9cdbd2">

ik heb ook nog de blade pagina aangepast zodat je kon zien welke foto je kiest en laat dan rechtbovenin de foto zien naast de profiel naam
<img width="1280" alt="image" src="https://github.com/aidan1106/security/assets/144107979/1d982912-902e-4e20-aec1-751374334c41">


ik had hier daarna nog een probleem mee omdat ik was vergeten om de storage te linken maar toen ik hem deed linken met deze command (php artisan storage:link) werkte alles


# resultaat:
<img width="1277" alt="image" src="https://github.com/aidan1106/security/assets/144107979/616c38de-2686-4c4b-bee6-6d7c265638ce">



# Bronnen:
https://laravel.com/docs/10.x/filesystem
https://laravel.com/docs/10.x/requests#storing-uploaded-files
https://www.youtube.com/watch?v=986iFLWJ8o8