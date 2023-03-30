## March 2023 ERD

With the release of Education Cloud - and because Student Success Hub will no longer be sold - we are back to one ERD. That said, we did work on a crosswalk between Education Data Architecture objects and Education Cloud objects. We anticipate we will have a second ERD for Education Cloud as we move forward with the solution.

![Transfer Credit Entity Relationship Diagram for EDA](https://user-images.githubusercontent.com/28808003/228940299-c3412c34-f207-4c49-ab5a-49d47cf23e1e.png)



## May 2022 ERDs

Now, there are two ERDs. One is a version that uses custom objects. The other is a version that uses objects available only in the Student Success Hub product. The custom object version uses the same name as the Student Success Hub version to keep them aligned. That way, if a school uses the custom version, it will be an easy migration to Student Success Hub if they later license that product.

Transfer Credit ERD - Custom Object Version (No Student Success Hub:
(https://github.com/SFDO-Community-Sprints/transfer-equivalency-credits-eda/blob/master/Transfer%20Credit%20ERD%20-%20Custom%20Object%20Version%20(No%20Student%20Success%20Hub).png)

Transfer Credit ERD - Student Success Hub Version:
(https://github.com/SFDO-Community-Sprints/transfer-equivalency-credits-eda/blob/master/Transfer%20Credit%20ERD%20-%20Student%20Success%20Hub%20Version.png)

## Nov. 2021 ERD

![Transfer Credit ERD v2](https://github.com/SFDO-Community-Sprints/transfer-equivalency-credits-eda/blob/76baa0fddff10e5469bd893d6f50773882753751/diagrams/Transfer%20Credit%20ERD%20062021.png)

Future Enhancements: 
* Add the Education History object and link it to Transcript. (Decided in Oct ‘21)
* Remove the link between Transcript and Application. (Decided in Oct ‘21)
 
This version was created at the Philly Sprint. 

See Also: [EDA Entity Relationship Diagram](https://powerofus.force.com/s/article/EDA-Entity-Relationship-Diagram) in the EDA Documentation   

## Past ERDs

![ERD](https://raw.githubusercontent.com/SFDO-Sprint-2019-Detroit/transfer-equivalency/master/diagrams/ERD.png)

This version was created at the Detroit Sprint. The Course object has two record types: Internal and External. 