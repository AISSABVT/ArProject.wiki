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
***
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
    // Update is called once per frame
 //   void Update () {
 //       if (Input.location.isEnabledByUser) {
 //           if (!firtTime)
 //           {
 //               string latitude = Input.location.lastData.latitude.ToString();
 //               string longitude = Input.location.lastData.longitude.ToString();
 //               string altitude = Input.location.lastData.altitude.ToString();
                
 //               Position = "latitude: " + latitude + "\n Logitude: " + longitude + "\n altitude: " + altitude;
 //               textToDisplay.text = Position;
 //           }
 //           else
 //           {
 //               Input.location.Start();
 //               firtTime = false;
 //           }
            
 //       }
 //       else
 //       {
 //           //textToDisplay.text = "Gps must be active";
 //           firtTime = true;
 //       }
	//}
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