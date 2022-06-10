# Member Data Record
Parameter | Type | Optional / Editable | Description
----------|------|-----------------|------------  
avatarId | `string` | read-only | unique id of the 3D avatar in the Bodygee system (read only)
scanDate | `string` | read-only  | date/time of the scan. Format: `2021-07-23T11:39:47Z`
modified* | `string` | read-only  | date/time of last change. Format: `2021-07-23T11:39:47Z`
circumference | `List` | read-only  | List with all circumference measurements
... chest | `double` | read-only | Chest circumference [cm]
... waist | `double` | read-only | Waist circumference [cm]
... belly | `double` | read-only | Belly circumference [cm]
... hip | `double` | read-only | Hip circumference [cm]
... upperArmLeft | `double` | read-only | Left upper arm circumference [cm]
... upperArmRight | `double` | read-only | Right upper arm circumference [cm]
... thighLeft | `double` | read-only | Left tight circumference [cm]
... thighRight | `double` | read-only | Right tight circumference [cm]
... calfLeft | `double` | read-only | Left calf circumference [cm]
... calfRight | `double` | read-only | Right calf circumference [cm]
bodyComposition | `List` | read-only  | List of all body composition values [🛈](https://support.bodygee.com/hc/en-us/articles/360002325337)
... weight* | `double` | read-only | Weight [kg]
... bodyfat* | `double` | read-only | Relative body fat [%]
... bodyfatKg* | `double` | read-only | Absolute body fat [kg]
... leanMass* | `double` | read-only | Relative lean mass [%]
... leanMassKg* | `double` | read-only | Absolute lean mass [kg]
... bmi* | `double` | read-only | Body mass index [kg/m²]
... rmr* | `double` | read-only | Resting Metabolic Rate [kcal]
... whr | `double` | read-only | Waist-hip ratio

\* _Some values may change when the member's profile is changed (weight, gender, age, height)._  

***

# Get member data
Get measurement data from a member
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}/data`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

## Success Responses
`200 OK`
```
[
  {
    "avatarId": "0000011269",
    "scanDate": "2020-12-01T00:00:00Z",
    "modified": "2021-07-23T11:39:47Z",
    "circumference": {
      "chest": 95.5,
      "waist": 73.5,
      "belly": 76.0,
      "hip": 95.0,
      "upperArmLeft": 28.0,
      "upperArmRight": 29.5,
      "thighLeft": 55.5,
      "thighRight": 55.0,
      "calfLeft": 35.0,
      "calfRight": 35.0
    },
    "bodyComposition": {
      "weight": 57.7,
      "bodyfat": 24.0,
      "bodyfatKg": 13.8,
      "leanMass": 76.0,
      "leanMassKg": 43.9,
      "bmi": 21.7,
      "rmr": 1311,
      "whr": 0.77
    }
  },
  ...
]

```
## Error Responses
`401 Unauthorized` => `ACCESS-TOKEN` is missing or not valid anymore. Please request a new one.  
`400 Bad Request`, `404 Not Found` or `422 Unprocessable Entity` => Please check response object
```
{
  "error": NNN,
  "Name": "Name of the error",
  "Details": "Detailed description of the error"
}