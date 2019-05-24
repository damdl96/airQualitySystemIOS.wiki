# Welcome to the airQualitySystemIOS wiki!

## Lets get our project ready...

once we download the project we have to navigate to our project's folder...

`cd "Project folder"`

We must install our dependencies into our project, in this case we use cocoapods. For the first step i recommend you to check if you have cocoapods installed on your mac, for this you'll need to use the next command:

`pod --version`

If there is no answer or an error is prompted, it means that you don't have cocoapods installed, for its installation...

Im suppusing that at this point cocoapods its working on your mac so the next step is to go back to our project folder as i pointed earlier...

`cd "Project folder"`

And for our first step we proceed to add our pod file with the next command:

`pods init`

then to see if the Podfile successfully added to our project we prompt the next command in our terminal

`ls`

now, if we execute the next command

`vi Podfile`

(Again im assuming you know how vi text editor works...)
The next data will show:

```
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'FirebaseTest' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for "Project name"

end
```

in order to add our dependencies all we need to do is reference them in the Podfile likewise:

```
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'FirebaseTest' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for "Project name"

pod 'Firebase/Analytics'
pod 'Firebase/Database'

end
```

then... we make execute the next command:

`pod install`

this will create a new workspace in our working folder:

<img width="201" alt="Screen Shot 2019-05-24 at 1 17 17 PM" src="https://user-images.githubusercontent.com/42248810/58348775-29b40a00-7e27-11e9-9e01-ce44dbd7e6ad.png">

Then, lastly we open the signaled workspace (note thats the main workspace now!!)

**after that we can begin to use the app!🍻🎊**
