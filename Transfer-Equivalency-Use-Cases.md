There are currently five ways that an external Course from a different institution can transfer to an internal Course at your own institution by using the Course Transfer object.

# A: Transfer a Single Course Directly
In the first scenario, the course from the other institution maps directly to a course in your own institution. For example, Intro to Microeconomics at Mock Community College transfers to Principles of Microeconomics at your own Mock University. If a student meets a specific Grade Requirement and the external Course was taken within a specified date range, then the specific Number of Credits transfers to your institution. The Course Transfer record maps the external Course to the internal Course.

# B: Transfer a Course to One Plan Requirement for Multiple Program Plans
Second, the course from the other institution is transferred to Plan Requirements for different programs at your institution. For example, the external Course Intro to Microeconomics transfers to and meets the Core General Education Humanities requirement for both the Economics and Math Program Plans. 

# C: Transfer a Single Course to Multiple Courses and Plan Requirements
A single external course can transfer to multiple internal courses and plan requirements. Transfers can fulfill requirements that aren’t mapped to a number of credits. For example, Economics 201 at Mock Community College could transfer to several math, economics, or humanities classes.

# D: Filter External Transfers
You can use the Status and Date fields to help determine if an external course can transfer to your university. For example, if the Status of a course taken from Mock Community College is inactive, or if a class was taken too long ago, you can stop the transfer to your university.

# E: Transfer a High School Course 
The external Course that you transfer to your institution doesn’t have to be from another higher ed institution. The Course Transfer object supports high school courses as well. For example, you can map the external Course AP English to your internal General Education Humanities requirement for any Program Plan, such as Economics. Use an Academic Program Account to represent that the external Course was taken at a secondary school, not a postsecondary school.

# Other Potential Use Cases
## Window Shopping
A student can make sure that the classes they’re going to take at their current school match with courses at a college that they might transfer to later.

## Semesters to Quarter (1.5:1)
Use case, semesters to quarter (1.5 to 1) - Student takes Course A for 3 quarter credit hours and Course B for 3 credit hours. When you go to look at the articulation table, you would have to match .5 to 1. Maybe we would have to show a message to applicants to say “If you took Course A and Course B, you could match to Course C.” We would need to think about the applicant experience (self reporting) vs. the internal experience when they’re updating records. 

# Unsupported Use Cases
At this time, credit can only be transferred from one external Course to one or more internal Courses or Plan Requirements. You can't transfer multiple external Courses to the same internal Course or Program Plan. For example, Intro to Microeconomics, Math 101, and Economic Analysis 101 can't all map to Economics 201.

# Reference Image
![use cases](https://raw.githubusercontent.com/SFDO-Sprint-2019-Detroit/transfer-equivalency/master/diagrams/useCases.png)