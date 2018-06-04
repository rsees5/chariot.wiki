## In this step you will set up your Unity project for augmented reality using Vuforia. After completing this step, you will be able to add objects into your scene which will appear when you view your AR target image.

1) Open Unity and create a new 3D project.  

2) Enable Vuforia in Player Settings by going to **Edit -> Project Settings -> Player** and checking the Vuforia Augmented Reality box under XR Settings in the Inspector window.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/EnableVuforia.png)  

In the same menu, under Other Settings - Configuration, change the API Compatibility Level to .NET 2.0.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/API_Settings.png)  

2) To set up your AR environment, go to **GameObject -> Vuforia -> AR Camera**. You may get a pop-up window saying that Vuforia needs to import assets; click Import and give it a minute. After that finishes, your scene should look like this:  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/ReadyScreen.png)  

We won't be needing the Main Camera in this scene - you can delete that by right-clicking it and selecting **Delete** or just selecting it and hitting the **Delete** key on your keyboard. We will be focusing on the AR Camera for this scene.  

3) Click on the AR Camera and click the **Open Vuforia Configuration** button in the Inspector window.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/ARCameraMenu.png)  

4) Add a Vuforia license key. If you click the **Add License** button in the Inspector window, it will open a web browser to the Vuforia Developer page. Log in to the account you created in Step 1 and click on the **Get Development Key** button under the License Manager tab.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/LicenseManager.png)  

Follow the instructions and click on your newly created license key. Copy the text in the box and paste it directly into the App License Key box in Unity.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/LicenseKey.png)  

5) Add a database containing the visual targets you want to use for your AR environment. Clicking the **Add Database** button in the Inspector window will open a web browser to the Vuforia Developer Target Manager. Click **Add Database** to create a new database, and click **Add Targets** to upload your target files. If you need to generate a target image, try [this online AR image generator](http://www.brosvision.com/ar-marker-generator/).  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/TargetManager.png)  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/TargetManagerReady.png)  

After you have uploaded all your target images, click the **Download Database** button and import it into your Unity scene by double-clicking the downloaded file and clicking **Import**. You should see your database appear under the Databases menu; click the box next to it to load it, and an option will appear to Activate it - click that one as well.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/AddDatabase.png)  

6) Finally, add an ImageTarget to your scene to establish your AR Setting. To do this, select **GameObject -> Vuforia -> Image**. In the Inspector window, under Image Target Behavior (Script), change the Database to your imported database, and in the Image Target drop down menu you will see all the images you included in your database. You can also change the scale of your image under Transform. Repeat this step for every image target you want to include in your project.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/ImageTarget.png)