# ArProjet

***

Arprojet est une application d'accompagnement informatif  tel qu'un musée, une journée portes ouvertes, un monument.
Le projet utilise actuellement Vuforia (https://www.vuforia.com/) et Unity (https://unity3d.com/).

***
Pour l'instant l'interface de création d'élément à être mis sur l'application passe par unity.
Plusieurs solutions sont possible pour ne plus dépendre d'unity, en se passant de creation supplémentaire et en 
basant l'afficahge inApp sur des modèles de base déjà présent ou les données chargée depuis un serveur donne les informations supplémentaires.Par exemple L'application contient 4 type de représentations:
1. Que du texte supplémentaire, peut être appliquer avec une statue par exemple
2. Du textes et du son.
3. de la video.
4. du texte et une video
Pour ce faire le projet est décomposer en plusieures parties: le gps, pour la récupération de données gps, la récupération d'information d'une base de données  et finalement dans l'utilisation de la A.R afficher ce que la base de donnée demande quand on est proche d'un point.
***
## Données gps
Pour pouvoir faire de l'A.r sans marqueur mais par rapport à la position je me suis mis a m'entrainer sur Unity
le code sous unity est relativement simple et en me servant de l'exemple de la doc j'ai développer une petite application permettant de récuperé les infos gps (latitude,longitude,altitude,et un timestamp)

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.UI;

    public class displayLocation : MonoBehaviour {
    public Text textToDisplay;
    bool firtTime = true;
    bool win = false;
    int cpt;
    string Position;
    public Text compteur;
    public GameObject history;
    public Text historyText;
    float[] values = new float[]{ 46.19575f, 6.110231f, 476, 46.19574f, 6.110183f, 479 };
    // Use this for initialization
    void Start()
    {
        textToDisplay.text = "Localisation";
        cpt = PlayerPrefs.GetInt("cpt", 0);
        Position = "";
        compteur.text = cpt.ToString();
        historyShow();
    }
    public void SaveLoc()
    {
        PlayerPrefs.SetString("location" + cpt, Position);
        cpt++;
        PlayerPrefs.SetInt("cpt", cpt);
        compteur.text = cpt.ToString();
    }
    public void showLoc() {
        historyShow();
        for (int i = 0; i < cpt; i++)
        {
            historyText.text = textToDisplay.text+"\n"+PlayerPrefs.GetString("location" + i);
        }
    }
    public void historyShow() {
        history.SetActive(!history.activeSelf);
    }
    public void purge()
    {
        PlayerPrefs.DeleteAll();
        cpt = 0;
        compteur.text = cpt.ToString();
        historyText.text = "";
    }
    public void StartRecord()
    {
        StartCoroutine(CheckGps());
    }
    IEnumerator CheckGps() {
        // First, check if user has location service enabled
        if (!Input.location.isEnabledByUser)
            yield break;

        // Start service before querying location
        Input.location.Start();

        // Wait until service initializes
        int maxWait = 20;
        while (Input.location.status == LocationServiceStatus.Initializing && maxWait > 0)
        {
            textToDisplay.text = maxWait.ToString();
            yield return new WaitForSeconds(1);
            maxWait--;
        }

        // Service didn't initialize in 20 seconds
        if (maxWait < 1)
        {
            textToDisplay.text = "Timed out";
            yield break;
        }

        // Connection has failed
        if (Input.location.status == LocationServiceStatus.Failed)
        {
            textToDisplay.text = "Unable to determine device location";
            yield break;
        }
        else
        {
            // Access granted and location value could be retrieved
            textToDisplay.text = "Latitude: " + Input.location.lastData.latitude + "\n Longitude: " + Input.location.lastData.longitude + "\n  altitude: " + Input.location.lastData.altitude + "\n Horizontal accurency: " + Input.location.lastData.horizontalAccuracy + "\n timestamp: " + Input.location.lastData.timestamp;
        }

        // Stop service if there is no need to query location updates continuously
        Input.location.Stop();
    }
}

## Récupération d'info sur internet
La récupération d'information sur une base de données en ligne peut se faire en passant par une page php tierce qui va faire un retour des différentes information sur la base (le faire en get ou post semble le meilleur moyen de récupérer des infos sans avoir une montagne de texte à gérer, pour le get il suffit d'arranger l'url pour le post une classe fille de la WWW ,la WWWform permet d'envoyer en post). Unity possède une class "WWW" qui permet de faire ce genre de requêtes, la class se construit avec une url en attribut qui fera la requête sur la page. Le retour sera le text html de toute la page (d'où l'importance de faire une page en pur php et d'echo seulement les informations à retrouver). La class WWW permet aussi de récupérer les images présentes sur la page mais seulement en textures, elle peuvent être cependant transformée en sprite (ce qui est utiliser pour afficher les images avec l'objet image d'unity)
<code>
**le code php**
    <?php
    /*
     * connection à la base de données
    */
    DEFINE("DB_HOST","127.0.0.1");
    DEFINE("DB_NAME","unityphp");
    DEFINE("DB_USER","");
    DEFINE("DB_PASS","");
    //fetch sur la bd
    $retour=getTest();
    foreach ($retour as $value) {
       echo "ID: ".$value["id"]." Nb:".$value["num"];
    }
    //connexion a la base de données
    function getConnexion(){
       static $dbb=null;
       if($dbb==null){
           try{
           $connectionString="mysql:host=".DB_HOST.";dbname=".DB_NAME."";
           $dbb=new PDO($connectionString,DB_USER,DB_PASS);
           $dbb->setAttribute(PDO::ATTR_ERRMODE,PDO::ERRMODE_EXCEPTION);
           }
           catch(PDOException $e){
               die('Erreur : '. $e->getMessage() );
           }
       }
       return $dbb;
    }
    /*
    * Recupère les infos sur la base de donnée
    */
    function getTest(){
       $connexion=getConnexion();
       $request=$connexion->prepare("SELECT * FROM `tabletest`");
       $request->execute();
       $resulat=$request->fetchAll(PDO::FETCH_ASSOC);
       return $resulat;
    }`
***
</code>
**Le code c#**
    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.UI;
   
    public class liaison : MonoBehaviour {
       public string url = "";//url cible
       public Text text_test;//objet text dans unity
       public GameObject img_test;//plane 3d dans unity
       public Image img;//objet image dans unity
       /// <summary>
       /// Des le début charge la page cible et une fois chargée en récupère le texte( html plein) et les images(en          
    textures);
       /// </summary>
       /// <returns></returns>
       IEnumerator Start () {
           WWW www = new WWW(url);//creation de l'objet www avec en parametre la page cible
           yield return www;//attente du chargement de la page
           text_test.text = www.text;//l'objet text dans unity affiche le texte de la page
           Renderer renderer = img_test.GetComponent<Renderer>();//récupère le composant de rendition d'un objet 3d    
    (img_test ici)
           renderer.material.mainTexture = www.texture;//applique la texture (qui est l'image chargé de la page) à l'objet 
    3D
    img.sprite=Sprite.Create(www.texture, new Rect(0, 0, www.texture.width,www.texture.height), new 
    Vector2(0.5f,0.5f));//affiche l'image récupéré en transformant la texture en sprite
       }
   }

## AR
pistes à suivre:
https://www.youtube.com/channel/UClm2DY6pj3ygKoKhEVr7KFw/videos