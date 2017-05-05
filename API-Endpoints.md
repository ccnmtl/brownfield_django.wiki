[TeamHistoryView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L502) - returns an .xml document that describes the team's current state. The Flash component calls this endpoint when initializing the simulation.

Url: [team/(?P<pk>\d+)/history/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L80)

Examples:
* Initial State
* Existing State

[TeamInfoView](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/main/views.py#L536) - As the user interacts with the simulation, the Flash component calls this view to save state.

Url: [team/(?P<pk>\d+)/info/](https://github.com/ccnmtl/brownfield_django/blob/master/brownfield_django/urls.py#L83)

Examples:
* Save Question
* Save Recon
* Save Visit
