## Filterable list
**Presentational** component, needs *state*.
Each has:
* Search bar (allows to filter jobs by keyword) (?)
* Group of filter buttons, e.g.:
  * *candidates*: successful, unsuccessful, in progress;
  * *roles*: applied for, match my skills (non-applied for)
* List of items (roles / candidates)

## List items
### Candidate List item (seen by hosts)
The list appears for a specific role, showing the candidates that are interested (i.e. have applied).
Render a Bootstrap table row with the following table data:
* **Candidate name** w/ **Link** to profile (to open up modal)
* **Profile photo**

## Roles list item (seen by candidates)


## Roles list item (seen by hosts)
Each item in the list of offered roles (host view) will be a **presentational** component taking *props*, with:
* **Role name** (w/ Link to the role modal)
* **Number of applicants**
* Number of available positions (?)
* Number of accepted candidates (?)
* List of candidates interested, each with
  * Name(options to mark them as successful / unsuccessful)

## Modals
### Candidate profile modal
**Presentational** component, needs *state*. Appears when clicking on candidate name (w/ link).

### Role details modal
**Presentational** component, needs *state*. Appears when clicking on role title (w/ link).

### Add role modal (?)
**Presentational** component, needs *state*. Overlaid on host page, when clicking on 'add role' button.

### Update role modal (?)
**Presentational** component, needs *state*. Overlaid on host page, when clicking on 'update role' button.

## Navigation items
### Navbar
**Presentational** component, *no props*.

### Footer
**Presentational** component, *no props*.