# Netflix Class

## Variables

| Variable Name      | Type               | Description                                                      |
|--------------------|--------------------|------------------------------------------------------------------|
| Netflix.**Id**       | string           | The user identifier to hel the api know wich user is connected.  |
| Netflix.**Profiles** | ProfileContainer | Contains the available netflix profiles for the current account. |

## Methods
| Method Name                         | Return Type             | Description                                                                         |
|-------------------------------------|:-----------------------:|-------------------------------------------------------------------------------------|
| Netflix.**GetViewHistory()**        | Task<List<ViewHistory>> | Get the whole viewing history of the currently active profile.                      |
| Netflix.**GetViewHistoryFromPages()** | Task<ViewHistory>       | Converts the ViewHistory pages list to a single object.                             |
| Netflix.**GetTotalWatchTime()**     | TimeSpan                | Get a timespan of how long the currently active profile has watched.                |
| Netflix.**LoadNetflixProfiles()**   | Task                    | (Re)loads the netflix profiles associated with the current account.                 |
| Netflix.**SwitchProfile(Profile)**  | Task                    | Switches the active profile.                                                        |
| Netflix.**GetHomePageList()**       | Task<Lister>            | **[Not working]** Gets a list of list of movies that loads on the netflix homepage. |
| Netflix.**Search(SearchRequest)**   | Task<SearchResult>      | Search on a advanced way to video/person information.                               |
| Netflix.**Search(SimpleSearch)**    | Task<SearchResult>      | Use preprepared search queries for faster searching and a bit less of a headache.   |