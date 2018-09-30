For project increment one our team focused on standing up the bare bones functionalities of the app. Our priorities were to a) get the app stood up with pages scaffolded for future work, b) to integrate the camera functionality so that future work could focus on submission of pictures for product recognition, and c) bare bones api integration as a proof of concept. We were successful on all counts, and were able to also implement local registration and login into the app. Integrating this functionality took a good amount of work. We were able to find solid documentation about integrating both routing and the camera component into our app, which took a lot of external packages, as seen in our package.json file below.

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/currentInstalledPackages.png)

Integrating the camera component was much easier than expected as ionic has an excellent library for native camera support. The camera library also supports build on the majority of web devices, so we were able to demonstrate camera functionality without deploying the app to a device.

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/cameraIntegration.png) 

Finally we reached further than planned and integrated ICP 6 into the project increment. We designed a local login/registration solution complete with input validation. We did not implement the backend of the login yet, so users can register new accounts but those accounts are not currently stored. The login code is similarly limited; if mocked out the login functionality works perfectly.

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/registrationNoFields.png)

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/badPassword.png)

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/registered.png)

All in all this was a good increment for our team as we accomplished more than we expected, and were able to stand up the mobile app with the basic structure/important features mostly in place.

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/work.png)

I focused the majority of my efforts on establishing the code base/standing up the app/integrating oauth and the camera. Hongkun Jin focused on UI design and mockups, UML, wireframes, and UI implementation in a starter app for porting. Unfortunately, our two classmates, Joshmitha Tammerhardy and Anusha Jasti did not contribute to this iteration as fully as they could have. They were tasked with API integration and proof of concepting. They contributed 0 documentation or diagrams, and 70 lines of code. The api integration does not currently work, and it was not placed in the app but rather in a loose html file in the repo. 

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/contributions.png)

A team meeting has been called for Tuesday, 2 Oct 2018 to ensure responsibility is more evenly distributed.



Code link:
https://github.com/spexican924/CS5551_team13_Project/commit/58b54aa2f8ecd300794dddaad41c628ca9601b35