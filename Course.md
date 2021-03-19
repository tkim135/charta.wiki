A `Course` represents a course offered by Stanford University. It contains all the general information for the course as displayed on Explore Courses. This information is then presented to our users to allow them to select from it and adjust it for their specific plan.

We have both `UserCourse` and a `Course` due to the fact that 'Course' will contain the general information of the course, i.e. when it is offered and the number of units it's possible to take it for, while once selected by a student their 'UserCourse' will contain which quarter they selected to take the class in and the specific number of units they chose to take it for. Two users may be in the same course (e.g., `CS 194W`), but if one is taking it for 3 units and the other for 4 units, they have different `UserCourses`. 

Below is class definition for `Course`, as found in `charta/components/data/course.tsx`.


```javascript
class Course {
    id: string;
    codes: Array<string>;
    description: string;
    GER: Array<string>;
    gradingBasis: string;
    minUnits: number;
    maxUnits: number;
    studyPartners: Array<string>;
    terms: Array<string>;
    title: string;

    constructor(id: string, codes: Array<string>, description: string, GER: Array<string>, gradingBasis: string, minUnits: number, maxUnits: number, studyPartners: Array<string>, terms: Array<string>, title: string) {
        this.id = id;
        this.codes = codes;
        this.description = description;
        this.GER = GER;
        this.gradingBasis = gradingBasis;
        this.minUnits = minUnits;
        this.maxUnits = maxUnits;
        this.studyPartners = studyPartners;
        this.terms = this.sortTerms(terms);
        this.title = title;
    }
}
