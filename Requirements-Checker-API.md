The general degree requirements checker compares a user's planned courses to Stanford's general degree requirements (WAYS, THINK, Writing) and allows a user to see their remaining requirements to fulfill.

<img src="https://github.com/tkim135/charta/raw/main/wiki/show_ways.png" width=600>

We first generate a general requirements list from the required units Stanford has specified for graduation. We then retrieve all of a user's current courses in their planner (<a href="https://github.com/tkim135/charta/wiki/UserCourse">'UserCourse' model</a>) stored in the user database. For each course code we will also retrieve the general information for it (<a href="https://github.com/tkim135/charta/wiki/Course">'Course' model</a>) stored in the classes database. From that point, if the user specified the WAYS they are trying to fulfill with a class (courses can fulfill multiple options) we will subtract the course units from their remaining requirements. Otherwise, we will check the WAYS a course can potentially fulfill and automatically select a WAYS requirement the user has yet to fulfill.

<img src="https://github.com/tkim135/charta/raw/main/wiki/req_checker_process.png" width=800>