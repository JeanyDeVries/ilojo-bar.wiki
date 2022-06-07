 # Talk with Joost
Our standup with Joost went well. We talked about our first contact with the client and how it all went. We didn't had any time to code yet so we talked about what Femke wanted and how we implemented it in our concept. 

# Talk with the client
This time we had something to show to our client. We had our concept plus already some code that shows how it would look like. Femke was positive of the 3D building someone had made for us, only the angel was a bit too big. The styling corresponded with the buidling and it's history. We had a nice setup with our visualisation of the user experience. She was happy we used her panels/windows idea to show the stories. The only thing she wanted was a visual of all the panels of the building and then let it zoom in to the specific panel. She also wanted a fallback if the 3D model would't work. She said a video with a zoom in of the building would be nice. Pepijn and Julian had a checkbox to switch between an image and the 3D model. This way the users who do not have enough power to load the model could still see the building and use the site. This is something I wanted to implement to our project as well.

# My part
On monday I worked further on three.js and I made it work. I thought I had to import some files from the node modules, but I could just add the files I needed locally. This worked! I then let the building rotate horizontally. Plus I disabled the controls of the users so that it could not zoom in our out. The only controls the user had was to drag the building horizontally. I also added a transparent background so it could fit the rest of the html elements in there. 

We needed to have the option to go to the next or previous stories when in the story pages. So I dove into the API we made. I added methods that calculated which was the next or previous story and returned the url we needed. In our html I checked if the url existed and if not it would not show the button. So if there was no next story, the button 'next' would just be hidden. 

We got our new model as well. So I implemented it and changed it a bit to our liking. I changed the looks a bit so it would fit the liking of our client better, made the angel smaller and the building whiter (she said the building was white). 

I made a base of the home screen. The model would be shown in the middle and a discover button would be shown on the bottom of it. 

At last I made a checkbox to switch between the image and the 3D model. The 3D model only loads when the checkbox is enabled. After that you can enable it again and the model would show instant, because it has already been loaded in. 
