# Downloading the data
We use the <a href="https://github.com/StanfordCS194/Team3/wiki/ExploreCourses">ExploreCourses API</a> to download all relevant course data.
## classes_api/get_class_data.py
After establishing a `CourseConnection()` to connect to the ExploreCourses API, we initialize a `course_dict` that will become our YAML file. We download the past 5 years' worth of class data, and it takes around 400 seconds to loop through all years, schools (SoE, H&S, etc.), departments, and classes.

### `populate_course_dict` function
The `populate_course_dict` function populates the `course_dict` with the <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">dictionary format that we eventually see in the database itself</a>.

As seen below, there is a check built into this function to catch any parentheses, which in the vast majority cases are used for lists of cross-listed codes (for example, `CS 106A` is `Programming Methodology (ENGR 70A)`). However, there have proved to be some edge cases such as `CS 106X`, whose title is `Programming Abstractions (Accelerated)`, so this method is not fool-proof. Any issues found should be reported in the `Issues` page.
```python
        # trim title if cross-lists appended at the end within parentheses
        paren_index = course.title.find('(')
        if paren_index != -1:
            # if cross-lists in title
            course_dict[course.course_id]["Title"] = \
                    course.title[:course.title.find('(')-1]
        else:
            # if not, use full title
            course_dict[course.course_id]["Title"] = course.title
```