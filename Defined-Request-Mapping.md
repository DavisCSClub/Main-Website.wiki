### Main

Page  | Request Mapping | Notes 
----- | --------------- | ----- 
About | /about |
Committees | /committee/{committee_tag} | Path variable - committee tag
Event | /event/{event_id} | Path variable - event id
FAQ | /faq |
Home  | / |       
Timeline | /timeline | Optional request parameter, p, for page id

### Admin

Page | Request Mapping | Notes
---- | --------------- | -----
Carousel | /admin/carousel | 
Dashboard | /admin | 
Event Creation | /admin/events/event/create |
Event Editing | /admin/events/event/{eventId} |
Event List | /admin/events |
Login | /login |
User Profile | /admin/profile |

### Super
Page | Request Mapping | Notes
---- | --------------- | -----
User Creation | /admin/super/users/create |
User Editing | /admin/super/users/user/edit/{userId} |
User Listing | /admin/super/users |

