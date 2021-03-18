A `UserCourse` represents a course a student has taken or will take. Why do we need a `UserCourse` and a `Course`? Two users may be in the same course (e.g., `CS 194W`), but if one is taking it credit/no credit and the other for a letter grade, they have different `UserCourses`. 

The courses that a student has enrolled in/will enroll in are stored as a part of their user data in the Firebase database. Planning courses is a core feature of Charta; thus, `UserCourse` is one of the most important models in our code.

Below is class definition for `UserCourse`, as found in `charta/components/data/usercourse.tsx`.


```javascript
class UserCourse {
    code: string;
    reason: string;
    grade: string;
    units: number;
    ways: string;
    term: string;
    title: string;
    id: string;

    constructor(code: string, reason: string, grade: string, units: number, ways: string, term: string, title: string, id: string) {
        this.code = code;
        this.reason = reason;
        this.grade = grade;
        this.units = units;
        this.ways = ways;
        this.term = term;
        this.title = title;
        this.id = id;
    }

}

