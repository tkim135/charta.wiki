# Overview 
This is a Python API for scraping Stanford's Explore Courses site. We used this API to scrape all of our class data for our database, and below is a sample template the API provides as a way to loop through and print all courses for the 2017-2018 school year.

```python
from explorecourses import *
from explorecourses import filters

connect = CourseConnection()

# Print out all courses for 2017-2018.
year = "2017-2018"
for school in connect.get_schools(year):
    for dept in school.departments:
        courses = connect.get_courses_by_department(dept.code, year=year)
        for course in courses:
            print(course)
```

The specific ways that we modified this code to scrape all course data is outlined in this <a href="https://github.com/StanfordCS194/Team3/wiki/Scraping-Process">page</a>.

Also useful to our project was the data structure format of the `Course` class described in this <a href="https://github.com/jeremyephron/explore-courses-api/blob/master/explorecourses/classes.py#L374">file of the ExploreCourses API source code</a>, through which we were able to access fields such as minimum and maximum units, the General Education Requirements, etc.


# Installation
Type the following command in terminal to install:

`pip install explorecourses`


# Useful links

- <a href="https://pypi.org/project/explorecourses/">PIP page</a>