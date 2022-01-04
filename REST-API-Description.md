### Endpoints:

@PostMapping("/familymeals")
List<Meal> retrieveAllMealsForFamily(@RequestBody String familyCode) - familyCode is a simple String parameter, not JSON! i.e. korolko

	
@PostMapping("/familymembers")
List<Member> retrieveAllMembersForFamily(@RequestBody String familyCode) - familyCode is a simple String parameter, not JSON!


@PostMapping("/familyschedules")
List<Schedule> retrieveSchedules(@RequestBody String familyCode) - familyCode is a simple String parameter, not JSON!

@PostMapping("/familydateschedule")
public Schedule retrieveScheduleForFamilyAndDate(@RequestBody FamilyDate familyDate) - familyDate is a JSON String with familyCode and day i.e.
{
"familyCode": "korolko",
"day": "2022-08-01"
}
	
@PostMapping("/saveschedule")
public Schedule newSchedule(@RequestBody Schedule schedule) - schedule as a JSON String where schedule-id and schedule-modTime does not need to be filled. The dates can be in the following format: "2021-12-19" (time part does not have to be specified) i.e.
{
    "id": 0,
    "member": {
        "id": 1,
        "name": "Ewelinka",
        "creationTime": "2021-12-19T00:00:00.000+0100",
        "modTime": "2021-12-19T00:00:00.000+0100",
        "modUser": "admin"
    },
    "meal": {
        "id": 1,
        "name": "Pizza",
        "description": "Pizza mniam mniam",
        "creationTime": "2021-12-19T00:00:00.000+0100",
        "modTime": "2021-12-19T00:00:00.000+0100",
        "modUser": "admin"
    },
    "day": "2022-09-01",
    "creationTime": "2021-12-19T00:00:00.000+0100",
    "modTime": "",
    "modUser": "admin"
}

	
@PostMapping("/deleteschedule")
public boolean deleteSchedule(@RequestBody Schedule schedule) - same as saveschedule but I am still not sure, if id needs to be there, somehow the schedule needs to be found - we'll need to clarify that

	
@GetMapping("/login")
public ResponseEntity<Object> login(@RequestHeader("Authorization") String familyCodePass) - familyCodePass is a Basic Authentication String as Authorization header with user:password encoded with Base64 i.e. "Basic a29yb2xrbzprb3JvbGtv". It returns either OK (200 Code) or FORBIDDEN (403 Code)
