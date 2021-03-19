# Downloading the data
We use the <a href="https://github.com/StanfordCS194/Team3/wiki/ExploreCourses">ExploreCourses API</a> to download all relevant course data.
## classes_api/get_class_data.py
After establishing a `CourseConnection()` to connect to the ExploreCourses API, we initialize a `course_dict` that will become our YAML file. We download the past 5 years' worth of class data, and it takes around 400 seconds to loop through all years, schools (SoE, H&S, etc.), departments, and classes.

### `populate_course_dict` function
The `populate_course_dict` function populates the `course_dict` with the <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">dictionary format that we eventually see in the database itself</a>.