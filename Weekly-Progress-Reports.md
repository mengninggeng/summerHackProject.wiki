# Week 5

This week we gathered image assets for the icons of the app. We implemented our layout in Figma in Xcode. This process was not as successful
as we planned. One problem we ran into is linking the view controllers(different pages of the app) together. Linking buttons was easy but images required us to do more researching (we found out that you needed to use touch gestures to use images to link view controllers). One addition problem we ran into at the end of the week was that we built the links in the wrong storyboard, which prevented the app from running, therefore we recopied everything into the right storyboard. 

# Week 6

This week we focused on the AR aspects of the app. We went on YouTube to look up tutorials that covered how to use ARKit and SceneKit for Xcode. We learned how to import a 3d model from Turbosquid, change its properties and move it into Xcode. In addition, we learned how to move the model to a certain static location. After getting the basics, we needed to implement the user movement of the model. This step took a longer time to learn and implement.   

# Week 7

At the end of week 6 we discussed the many options of user interaction with the furniture. Some options include: dragging and dropping with finger, tap on screen buttons that move the furniture in the direction of the tap, and hold the furniture and physically walk to the location you want to place the object. We came to the conclusion that dragging and dropping is the better option because it better portraits the user's view of the environment. After deciding on the dragging and dropping, we noticed that the depth of the furniture was also important to the user's view. Adding the depth conflicted with the height of the object in respect to the ground. So what we did was place objects only when a plane is detected (mainly the floor). This allowed us to place all objects at a constant height and also allow us to control the depth of the the furnitures position relative to the camera. 

# Week 8

This week we finalized on the logo's design, created it, and added it to the app's icon. In addition, we found 50 more models of furniture. One problem we ran into this week was the camera resetting the scene/view after we add new furnitures from the add button on the camera page, which would just bring us to the discover page for furnitures. We decided to exclude the add button no the camera page, because it was repetitive since we already have a discover page tab. 

Reassessing the current progress, we decided that the next step was adding accounts and linking the information for each account to firebase. In order to do that, we started looking at tutorials of Firebase (how data is stored, and how to read from and write to Firebase.