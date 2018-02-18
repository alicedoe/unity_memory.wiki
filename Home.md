# Unity Project for Android : Manuel d'exploitation

<img src="https://raw.githubusercontent.com/alicedoe/unity_memory/master/public/screenshot1.PNG" width="50%"><img src="https://raw.githubusercontent.com/alicedoe/unity_memory/master/public/screenshot2.PNG" width="50%">

Petit wiki de référence pour ne rien oublier et pleurer sur mes malheurs rencontrés en codant avec unity snif ! non en vrai c'est vraiment sympa unity :) je part donc sur un jeux de carte ; Le memory pour ceux qui ne sont pas familier avec le principe on doit retrouver toutes les paires identiques dans un jeux de cartes posé face contre terre.

0. [Astuces](#astuces)
1. [Algorithme](#algorithme)
2. [PlayerPrefs](#playerprefs)
3. [Localization Manager : générale](#lmgene)
4. [Localization Manager : spécificité Android](#lmandroid)

## <a name="astuces">Astuces</a>

> **Comment déboguer avec un tel android** : 
> * Via Visual studio : Menu déboguer / Attacher le débogueur Unity / Attacher adresse ip en entrée / indiquer l'ip du téléphone + son port
> * Ligne de commande : `adb logcat -s Unity PackageManager dalvikvm DEBUG`
> * il faut les tools android qui comportent la commande adb / le téléphone en mode developpeur / et peut être la version unity de visual studio (je ne sais pas si elle est différente de la version standard)

## <a name="algorithme">Algorithme</a>

Lancement d'une nouvelle partie : 
* Nous jouerons avec un jeux de 26 cartes (donc 13 paires)
* Si _init = false on exécute la méthode _initializeCards()_ (le jeux n'est pas initialisé)
* _initializeCards()_ : 
> * Une boucle for qui tournera 13 fois dans une boucle for qui tournera 2 fois (on a les cartes en double on va donc attribuer à nos 26 cartes 'vides' 13 valeurs différentes 2 fois)
> * principe d'un tour de boucle i étant l'index : 
>> test commence à false & choice à 0 / dans une boucle while tant que test est faux nous attribuons à choice une valeur aléatoire entre 0 & 25, si la carte n°choice n'a pas de valeur attribué on lui donne la valeur i, test passe à false on sort de while (et ainsi de suite pour les 26 cartes)
> * nos 26 cartes ont désormais 13 valeurs différentes x 2
> * dans une boucle foreach nous parcourons nos cartes et sur chacune d'elle exécutons la méthode _setupGraphics()_ (méthode de l'objet _cards_)
> toutes nos cartes ont une valeur & un dessin attribué _init passe à true on peut jouer !

* _setupGraphics()_ : l'objet _cards_ possède un attribut __cardBack_ et __cardFace_, cette méthode initialise ces 2 attributs en attribuant l'image (toutes les cartes ont le même dos) du dos de la carte & l'image du devant de la carte qui correspond à la valeur qui lui a été attribué puis elle execute la méthode _flipCards()_

* _flipCards()_ : dans le cas de l'initialisation d'une partie cette méthode est chargée de mettre la carte face contre terre (durant la partie c'est elle qui retourne les cartes côté face visible)

Voilà pour le principe d'initialisation d'une partie

## <a name="playerprefs">PlayerPrefs</a>

On utilisera les PlayerPrefs pour sauvegarder des info que l'on pourra réutiliser quand on fera une autre partie, cas typiques : la sauvegarde du meilleur score / temps, la langue par défaut choisie etc ...

## <a name="lmgene">Localization Manager : générale</a>

On dit merci à unity et leur live training complet pour expliquer comment gérer les traductions de manière basique mais suffisante pour un petit jeux (ils expliquent même comment créer un éditeur json pour éditer en live via unity ses fichiers de traduction - je ne l'ai pas inclus dans ce jeux)

[![Alt text](https://i.ytimg.com/vi/5Kt9jbnqzKA/hqdefault.jpg?sqp=-oaymwEZCNACELwBSFXyq4qpAwsIARUAAIhCGAFwAQ==&rs=AOn4CLCSEs0lbEtf4u98k0hKaJH_lpJmRA)](https://www.youtube.com/watch?v=5Kt9jbnqzKA)

## <a name="lmandroid">Localization Manager : spécificité Android</a>

Malheureusement quand nous passons notre jeux en version Android il faut revoir quelques petites choses concernant les traductions, notamment la manière d'ouvrir le fichier json.

`#if UNITY_EDITOR`
     `string sourcePath = Path.Combine(Application.streamingAssetsPath, fileName);                `
`#elif UNITY_ANDROID`
     `string sourcePath = "jar:file://" + Application.dataPath + "!/assets/" + fileName;`
`#endif`
        
        `if (sourcePath.Contains("://"))`
        `{`
            `// Android  `
            `WWW www = new WWW(sourcePath);`
            `while (!www.isDone) {; }                // Wait for download to complete - not pretty at all but easy hack for now `
            `if (string.IsNullOrEmpty(www.error))`
            `{`
                `File.WriteAllBytes(destinationPath, www.bytes);`
                `StreamReader reader = new StreamReader(destinationPath);`
                `var jsonString = reader.ReadToEnd();`
                `LocalizationData loadedData = JsonUtility.FromJson<LocalizationData>(jsonString);`
                `for (int i = 0; i < loadedData.items.Length; i++)`
                `{            `
                    `localizedText.Add(loadedData.items[i].key, loadedData.items[i].value);`
                `}`
                `reader.Close();`
            `}`
            `else`
            `{`
                `Debug.Log("ERROR: the file DB named " + fileName + " doesn't exist in the StreamingAssets Folder, please copy it there.");`
            `}`
        `}`
        `else`
        `{`
            `Debug.Log("Mac, Windows, Iphone FILEPATH : " + sourcePath);`
            `// Mac, Windows, Iphone`
            `if (File.Exists(sourcePath))`
            `{`
                `string dataAsJson = File.ReadAllText(sourcePath);`
                `LocalizationData loadedData = JsonUtility.FromJson<LocalizationData>(dataAsJson);`
                `for (int i = 0; i < loadedData.items.Length; i++)`
                `{`
                    `localizedText.Add(loadedData.items[i].key, loadedData.items[i].value);`
                `}`
            `}`
            `else`
            `{`
                `Debug.LogError("Cannot find file ! : " + Application.streamingAssetsPath + fileName);`
            `}`
        `} `