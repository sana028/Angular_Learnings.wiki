Routing guards:
 Guard is a security which provides user to not enter unauthorized pages. In Routing guards we have few guards which protect the angular application from unauthorized , and user not access able pages. Those  are
  1.canAtivate.
  2.canActivateChild.
  3.canDeactivate.
  4.CanLoad(deprecated) =>canMatch
  5.Resolve. 


canActivate => used to authorize the user.

canActivateChild => used to authorize the nested children components .

canDeactivate => used to alert user when navigating to another page with out saving data.

canLoad or canMatch => used to authorize the user access to specific pages based on user role.

Resolve => used to fetch the data  before router active