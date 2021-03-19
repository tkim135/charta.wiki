# Overview
This is a component inside of the Home page where the user can plan courses.

# Preview
<img src='https://github.com/StanfordCS194/Team3/blob/main/wiki/planner.png'/>


* Add a quarter: Clicking the `Add a quarter` button will bring up a tile where users can select the term and year for the quarter. On completion, the quarter is added to the planner and is displayed on the main page
<img src='https://github.com/StanfordCS194/Team3/blob/main/wiki/add_quarter.png'/>

*  Delete a quarter: Clicking the `x` on the top left of each quarter tile will lead to the quarter being deleted permanently. The database for the user will also be updated.

* Add a course: In the quarter tile, clicking the `Add class` button will bring up a tile where users can input information for the course they want to add. If a user tries to add a course with incorrect information (the wrong number of units), an error message is displayed. 

<img src='https://github.com/StanfordCS194/Team3/blob/main/wiki/add_course.png'/>

* Delete a course: Users can delete a course by clicking the red button by the course in the quarter tile

# Functionality 

|Field/Button/View      |Purpose                                                                   |Data  |
|-----------------------|--------------------------------------------------------------------------|------|
|"Add quarter" Button   |User can add a quarter to academic plan.                                  |N/A   |
|"Delete Quarter" Button|User can delete a quarter and the quarter is removed from the planner.    |N/A   |
|"Add course" Button    |User can add a course to a quarter.                                       |N/A   |
|Term field             |User selects an academic term.                                            |String|
|Year field             |User enters a year for their quarter                                      |Int   |
|"Add" Button           |User confirms the information and the course or quarter is added.         |N/A   |
|"Cancel" Button        |User cancels the operation and the quarter or course is not added/deleted.|N/A   |
|"Delete Class" Button  |User can delete a class and the class is remove the quarter.              |N/A   |
|Course Code field      |User enters the course code for their desired course.                     |String|
|Units field            |User enters the number of units for the class                             |Int   |




