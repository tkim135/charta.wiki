Why do we need a `User Course` and a `Course`? 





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

}```
