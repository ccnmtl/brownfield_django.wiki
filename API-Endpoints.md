### [TeamHistoryView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L502)  
Returns an .xml document that describes the team's current state. The Flash component calls this endpoint when initializing the simulation.

Url: [team/(?P<pk>\d+)/history/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L80)

Returns:
* Initial State
* Existing State

### [TeamInfoView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L536)  
As the user interacts with the simulation, the Flash component calls this view to save state for site history explorations and and visual recon.

Url: [team/(?P<pk>\d+)/info/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L83)

Input:
* [Save question data]()
* [Save recon data]()
* [Save visit data]()

Returns:
* ```<data><response>OK</response></data>```

### [TeamPerformTest](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L600)
As the user selects and perform tests, the Flash component calls this view to save state.

Url: [team/(?P<pk>\d+)/test/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L84)

Input:
* [Save excavation test]()

Returns:
* ```<data><response>OK</response></data>```

### [BrownfieldHistoryView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L443)
This view is used to demo the Brownfield simulation. It returns an .xml document that describes an initial starting state.

Url: [demo/history/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L77) 

Returns:
* Initial State

### [BrownfieldInfoView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L426) and [BrownfieldTestView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L460)
These views are used to demo the Brownfield simulation. As the user executes tests, performs visual recon and explores the site history, this view mocks state saving operations. No data is actually saved.

Url: [demo/info/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L76) and [demo/test/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L78)

Returns:
* ```<data><response>OK</response></data>```
