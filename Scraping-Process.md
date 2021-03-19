# Downloading the data
We use the <a href="https://github.com/StanfordCS194/Team3/wiki/ExploreCourses">ExploreCourses API</a> to download all relevant course data.
## classes_api/get_class_data.py
After establishing a `CourseConnection()` to connect to the ExploreCourses API, we initialize a `course_dict` that will become our YAML file. We download the past 5 years' worth of class data, and it takes around 460 seconds to loop through all years, schools (SoE, H&S, etc.), departments, and classes.

### `populate_course_dict` function
The `populate_course_dict` function populates the `course_dict` with the <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">dictionary format that we eventually see in the database itself</a>. Note that this format means that the unique identifier of courses at the highest level is the 6-digit course IDs (eg. `100659`, and not codes like `ORALCOMM 117`). The reason for this is that cross-listed classes would result in duplicated courses if course codes were the keys, but would not result in duplicated courses if these 6-digit course IDs are the keys.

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

The list of class codes and terms are updated every time the class is seen again in a previously unseen class code or term. One additional thing I should have done but didn't have the foresight to at the time was to update the `Min Units` and `Max Units` also; currently, those values are based on the first time a particular class has been offered, and a small handful of classes have changed their unit counts over the years.

## classes_api/course_id_based.yaml
The output file from running the `get_class_data.py` script above.

## classes_api/convert_to_json.py
A python script to convert a YAML file to a JSON file if needed, but was ultimately not necessary in our flow of execution.

# Uploading the data
We use the <a href="https://github.com/StanfordCS194/Team3/wiki/Firebase">Firebase API</a> to upload the outputted YAML file from the previous step.
## classes_api/upload_to_firebase.py
The file requires 3 command-line arguments: a path to a `serviceAccountKey.json`, the path to the data file, and the name of the collection to upload to in the database. The difficult step in this case is acquiring a `serviceAccountKey.json` from Firebase, and <a href="https://stackoverflow.com/a/49039675">this StackOverflow answer</a> does a good job explaining how to acquire this file through the Firebase UI.

The `import_data` function then gains the credentials from the `serviceAccountKey.json` through the `credentials.Certificate()` call to Firebase, and the data from the YAML file is loaded to the collection whose names was specified in the command-line argument.

In our specific case, our 12~13 MB of data took around 30 minutes to upload to Firebase through this file.