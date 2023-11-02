# Introduction

This written report will discuss and document the development process of the creation of a Diet Application using NSB AppStudio. The report will begin by discussing the design of the application prior to its development including drafting and the utilisation of the application draw.io to sketch the layout of the application. It will discuss the structured management of time and the use of Excel to ensure deadlines for necessary functionality was met and ordering each proposed function of the application in order of importance/priority for development.

The report will then explore the implementation of the application including screenshots of both the code and visualisations of the code’s functionality within the application and explanations. It will discuss design choices, compromises that were made to ensure functionality and discuss both the goals that were met and the ones that couldn’t be accomplished.

The report will finish by evaluating the Unique Selling Point of the application and the potential future implementations of functions to improve the application.

# Discussion

The essential fundamentals to the successful development of an application as discussed in [this post](https://www.sciencedirect.com/topics/computer-science/application-design#:~:text=B.,will%20run%20on%20the%20database). It includes identifying a clear set of goals for the application, creating a structured plan for the development process of the application (time and layout) and consistently testing the application throughout its development life cycle to identify code issues and improvements that could be made.

To start the design of the Dieting Application, the outlined goals and visualization were sketched out as shown in the image below:

![Sketch](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/draft.jpg)

This basic draft for design and goal outline were then refined, starting with the design the application draw.io was utilized to create wire frames for the three application UI pages as shown below needed to fulfill the requirements of the Diet Application:

![Wireframes](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/UIWireframes.png)

The goals for the application were also refactored and organised and ordered based upon their priority to the app’s functionality, each goal was given a deadline and as displayed below the information was formatted using excel.

![Goals](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/goals.jpg)

The first goal (2) was to create a global header, the implementation of this goal was to create consistency between pages and navigation, this was achieved by the implementation of a hamburger menu displayed within the header of each page as shown alongside its code below:

![Navigation](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/navigation.png)

The next goal (3) of the application was to take user input for a daily calorie allowance, this idea was expanded upon by using the Harris-Benedict formula as discussed in [this post](https://www.verywellfit.com/how-many-calories-do-i-need-each-day-2506873) for calculating an individual’s Basal metabolic rate for burning calories based on their Age, Weight, and Height:

~~~
BMR = 66.47 + (13.75 x weight in kg) + (5.003 x height in cm) – (6.755 x age in years)
~~~

This number must then: x1.2 to calculate Active Metabolic Rate which is an individual’s daily calorie allowance.

The user interface created for the application is displayed on the home screen (as shown below) and allows the user to input their Weight / kg, Height / cm, and Age / year and then by entering the calculate button they are presented with their daily calorie allowance.

![CalorieAllowance](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/calorieallowance.jpg)

The code created to allow the application to take this input, calculate the calorie allowance and output it is displayed below:

![CalorieAllowanceCode](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/calorieallowancecode.jpg)

The next goal (4) was to develop a Meal page in which a user can input the calories for a meal they have eaten, as displayed below in both the UI and code, this was accomplished:

![CalorieInput](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/calorieinput.png)

The user input when the ‘Save’ html button is pressed stores the user input in the variable ‘myMeal’, the variable is then stored into a JavaScript array of items completing goal 5, which is then displayed through the HTML list on the UI ‘MealList’ completing goal 6.

The next goal of the application was to display the daily calorie allowance on the Meals page and compare it to the sum of the calories input via meals. This idea was developed on by both displaying the calories vs allowance and implementing a HTML progress bar to display the percentage of calories consumed for the day, the implementation is displayed below: 

![StoreCalories](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/storecalories.png)

As shown when a new meal is added to the ‘listMeal’ JavaScript array they are added together to and stored in ‘sum’ in the for loop, they are then displayed using inner.HTML alongside the previously stored/calculated calorie allowance from the homepage (completing goal 7). This is developed on as shown in the code by creating a HTML progress bar and appending it based on the basic calculation of:

~~~
let percent = sum / CalorieAllowance * 100
~~~

The resulting value is the percentage of calories for the daily allowance ingested and stored in the application via the input of meals.

The next goal (8) was to create a HTML button to save the meals to a new array and display them on via a HTML list on the Days page (9) including both the Date and the Calories, this was accomplished as presented below:

![HitGoal](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/hitgoal.png)

When the ‘Complete Day’ HTML button is clicked the date is stored in a variable ‘date’ and added to a HTML list ‘DateList’, the total sum of calories of the meals ‘sum’ is then added to a separate HTML list ‘CaloriesList’ and the HTML list ‘HitGoalList’ completes goal 11 by storing the value ‘Yes’ or ‘No’ based on whether the calorie intake (sum) is less than the calorie allowance (CalorieAllowance). These HTML lists are displayed within the ‘Days' page of the application and the data within the ‘Meals’ page is reset ready for new input.

Goal 10 was to create a delete option to remove items from the HTML lists within ‘Meals’ and ‘Days’ pages. The first attempt was to implement checkboxes, however there were many issues when attempting to bind a HTML checkbox to a JavaScript array ‘listMeal’ to select items in the array to be deleted, a compromise was therefore made to still achieve operability of a delete button within the application and was implemented only within ‘Days’ page. As shown below:

![Delete](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/delete.png)

When the delete button is clicked the first item in the HTML list is removed from the list for ‘CaloriesList’, ‘DateList’ and ‘HitGoalList’

![DeleteCode](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/deletecode.jpg)

Goal 11 was to improve the UI, this implementation was sustained throughout the development process of the application and involves consistency of colours and text by keeping the application in black and white so it is easy for any user (including colour blind) to use the application, the only vibrant colours displayed on the pages are those that involve user input, these colours are used to act as warning signals to a user so they can identify they are making changes to their data within the application. The application also maintains simplicity which is important for a successful application as discussed in [this post](https://fireart.studio/blog/10-key-characteristics-of-a-successful-mobile-app-for-every-business/) it accomplishes this by avoiding overcrowded text, it also involves consistency of navigation and is adaptive to changes in screen resolution as demonstrated below:

![ImproveUI](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/ImproveUI.png)

It accomplishes this adaptiveness by utilizing CSS and its border properties to fix the bounds of the HTML elements as shown below:

![AdaptiveCSS](https://github.com/JamieChopra/Diet-App.appstudio/blob/main/Writeup/AdaptiveCSS.png)

The Unique Selling Point of this application is its utilization of Harris-Benedict formula as unlike other Dieting Applications in which you are required to input a daily calorie allowance, this application takes input of an end users Weight, Height and Age and calculates a calorie allowance for the end users based specifically around the end users inputted characteristics.

# Evaluation

Overall, this written report has demonstrated the structured design process required prior to developing an application by utilizing tools including draw.io to create a UI prototype of the application and Excel to outline the step-by-step process of goals and deadlines to retain a structured development process.

It has also displayed the utilization of the fundamentals of application development including testing the applications functionality throughout its development, creating a consistent easy-to-navigate application, and maintaining adaptiveness so the application can be run on any sized device.

The possible goal of implementing user input of Fat, Carbohydrates and Protein as an option in replacement to calories as a meal could not be achieved within the timeframe, however it could later be implemented into the application, as 1g of Fat equates to 9 calories, 1g of Carbohydrates equates to 4 calories and 1g of Protein equates to 4 calories, these could therefore be taken as user input, converted into calories and stored within the ‘listMeal’ array.
