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
public Schedule newSchedule(@RequestBody Schedule schedule) 

	
@PostMapping("/deleteschedule")
public boolean deleteSchedule(@RequestBody Schedule schedule) 

	
@GetMapping("/login")
public ResponseEntity<Object> login(@RequestHeader("Authorization") String familyCodePass) - familyCodePass is a Basic Authentication String as Authorization header with user:password encoded with Base64 i.e. "Basic a29yb2xrbzprb3JvbGtv". It returns either OK (200 Code) or FORBIDDEN (403 Code)
