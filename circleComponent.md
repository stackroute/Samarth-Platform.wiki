## Circles 
   * a circle is a logical group on any entity and circle entity should have sum similarity.     

### Functionality

1. Create a circle:- a circle can be created by system admin,officer ,or coordinator or it can be created by system to provide grouping.     
2. Add entity to the circle:-
   * system admin can add the officer to the circle
   * officer can add the coordinator to the circle.
   * coordinator can add the candidate and jobs to the circle (this circle should be dynamic). 
3. People can join the circle.
4. people can leave from the circle.
   *  people can leave by them selves.
   *  any superior person can remove them by the group.
5. List of circles - to view all the circles (Quick view of circle)
6. Wall of the circle- this wall will have the detailed view with list of entities, messages     

### views of Functionality

1. In System admin starting page there will we one link or tab for circles.
   inside it.
    * create circle button.
2. Add participant button :- it will be inside the circle or group.
3. Join the circle 
   * it will come inside the coordinator profile page.
   * it will come inside the Addmin profile page.
4. Leave from the circle
   * officer ,coordinator, candidate will get the exit from the circle button in circle they are already added.  
   * superior person will get the remove from the circle button to remove the officer ,coordinator, candidate.

### Roles 
 1. P.C. will be using it.
 2. System Admin use it. 
 3. candidate will use it

### Json for Circle
	 [
	     circle:{
	            name:text(should be unique),
	            circleDiscription:text,
                circleType:["Impromptu","profiling","Social"],
                visuality:["public","Personal","shared"],
                createdBy :[{person}],
                createdOn:dateTime(),
                profilePic:'url',
                adminOfCircle:[{admin/coordinator}]
	     },
             user:{userId:text(unique),
                   userName:text,
                   profilePic:'url'
                   MemberCircle:['nameOfCircle1','nameOfCircle2','nameOfCircle3']
                  }

	]
   
### examples 
- Location can be a circle :- 
  * System admin can create circle Add coordinator or officer to the circle.
  * coordinator can create circle and add candidate or jobs to that circle.
- Industrious can be a circle :- 
  * System admin can create circle Add coordinator or officer to the circle.
  * coordinator can create circle and add candidate or jobs to that circle.

### wire Frames of circles
