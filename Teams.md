API endpoints related to team related statistics.


### Main page for stats by team
```
http://wcg-api.byrkje.land/teams
```
**Method**: GET  
**Corresponds to**: https://secure.worldcommunitygrid.org/stat/viewTeams.do

Returns main statistics page for Stats by Team.

### Statistics for a given team
```
http://wcg-api.byrkje.land/teams/:teamId
```
**Method**: GET  
**Corresponds to**: https://secure.worldcommunitygrid.org/team/viewTeamInfo.do?teamId=TEAMID

Returns statistics page for a specified team.

### Team leaderboards for all-time statistics 
```
http://wcg-api.byrkje.land/teams/all-time
```
**Method**: GET  
**Corresponds to**: https://secure.worldcommunitygrid.org/stat/viewStatsByTeamAT.do

#### Query parameters:
| **Key** | **Default**  | **Available**                            | **Description** |
|:--------|:-------------|:-----------------------------------------|:----------------|
| `sort`  | `avg-points` | `points`, `members`, `cpu`, `avg-points` | Sorts the leaderboard by param, descending |
| `type`  | `all`        | `all`, `unclassified`, `company`, `primary-school`, `secondary-school`, `junior-college`, `university-or-department`, `government-agency` | Shows only teams of the specified type |
| `country` | | [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) two letter country code |