# Sending requests

Using the Python [Requests](https://docs.python-requests.org/) package, either of these commands work:

```python
response = requests.post(api_url, data=rjson, headers=headers)  # rjson is a JSON string
```
or
```python
resp = requests.post(api_url, json=r, headers=headers)  # r is a Python dictionary
```
The response status is `201 created` and reason is `Created`. IDK why it works this way. The Requests [main API](https://requests.readthedocs.io/en/latest/api/) documentation seems to say the exact opposite for `json=` and `data=` arguments, but I frequently find requests to be counter-intuitive.

However, `requests.post(api_url, json=rjson, headers=headers)` causes `400 bad request` and raises:
>string indices must be integers

and `requests.post(api_url, data=r, headers=headers)` cases `500 internal server error` and raises:
>Request is not valid JSON.

## headers
You only need two headers to authenticate and set the application type to JSON.

```python
USERNAME = '<from Django>'
API_KEY= '<from Django Tastypie>'
{'Authorization': f'ApiKey {USERNAME}:{API_KEY}',
 'Content-Type': 'application/json'}
```
Get the username and API from the Django admin page. As explained in Tastypie [Authentication Options](https://django-tastypie.readthedocs.io/en/latest/authentication.html#authentication-options) you can set a signal to auto create an `ApiKey` when a new user is created
```python
# auto-create API keys
signals.post_save.connect(create_api_key, sender=User)
```

# The request contents & format
To send a JSON request, for the `/api/v1/cecmodule/` endpoint, the Python dictionary looks like this:

```python
r = {'Name': 'A10Green Technology A10J-S72-175',
 'Technology': 8,
 'Bifacial': '0',
 'STC': '175.091400',
 'PTC': '151.200000',
 'A_c': '1.300000',
 'Length': '1.576',
 'Width': '0.825',
 'N_s': '72',
 'I_sc_ref': '5.170000',
 'V_oc_ref': '43.990000',
 'I_mp_ref': '4.780000',
 'V_mp_ref': '36.630000',
 'alpha_sc': '0.002146',
 'beta_oc': '-0.159068',
 'T_NOCT': '49.900000',
 'a_ref': '1.981696',
 'I_L_ref': '5.175703',
 'I_o_ref': '1.149158e-09',
 'R_s': '0.316688',
 'R_sh_ref': '287.102203',
 'Adjust': '16.057121',
 'gamma_r': '-0.507200',
 'BIPV': False,
 'Version': 8,
 'Date': '2019-01-03',
 'created_by': '/api/v1/user/1/',
 'modified_by': '/api/v1/user/1/'}
```

>**Note**: I assume if the model resource doesn't have hydration methods for choices, then you will need to pass the integers like above for Version and Technology. This goes for any other inputs that need to be sanitized like BIPV and Date. IDK why Bifacial works, but I think it's because `'0'` and `'1'` are interpreted by Python as integers then cast to Python booleans by default.

The dictionary `r` can be turned into JSON. 

```python
>>> rjson = json.dumps(r, indent=2)
>>> print(rjson)
{
  "Name": "A10Green Technology A10J-S72-175",
  "Technology": 8,
  "Bifacial": "0",
  "STC": "175.091400",
  "PTC": "151.200000",
  "A_c": "1.300000",
  "Length": "1.576",
  "Width": "0.825",
  "N_s": "72",
  "I_sc_ref": "5.170000",
  "V_oc_ref": "43.990000",
  "I_mp_ref": "4.780000",
  "V_mp_ref": "36.630000",
  "alpha_sc": "0.002146",
  "beta_oc": "-0.159068",
  "T_NOCT": "49.900000",
  "a_ref": "1.981696",
  "I_L_ref": "5.175703",
  "I_o_ref": "1.149158e-09",
  "R_s": "0.316688",
  "R_sh_ref": "287.102203",
  "Adjust": "16.057121",
  "gamma_r": "-0.507200",
  "BIPV": false,
  "Version": 8,
  "Date": "2019-01-03",
  "created_by": "/api/v1/user/1/",
  "modified_by": "/api/v1/user/1/"
}
```

# Tastypie related fields & foreign keys
Note the `created_by` and `modified_by` fields are URI's that point to fields that must be manually defined in the Tastypie model resource and must point to a Tastypie resource for users defined in the `api.py` module. As shown in this [SO question](https://stackoverflow.com/questions/22688933/trouble-understanding-why-django-tastypie-post-fails-with-a-500-internal-error) if the `UserResource` and these `created_by` and `modified_by` fields are not defined in the `CECModuleResource` then the database will raise an exception:

>NotNullViolation: null value in column "created_by_id" of relation "parameters_cec_module" violates not-null constraint
DETAIL:  Failing row contains (21378, A10Green Technology A10J-S72-175, f, 2019-01-03, 49.9, 1.3, 72, 5.17, 43.99, 4.78, 36.63, 0.002146, -0.159068, 1.981696, 5.175703, 1.149158e-09, 0.316688, 287.102203, 16.057121, -0.5072, 8, 151.2, 8, f, 1.576, 175.0914, 0.825, null, 2025-04-20, null, 2025-04-20)

Then Django raises an exception as well:

>IntegrityError: null value in column "created_by_id" of relation "parameters_cec_module" violates not-null constraint
DETAIL:  Failing row contains (21378, A10Green Technology A10J-S72-175, f, 2019-01-03, 49.9, 1.3, 72, 5.17, 43.99, 4.78, 36.63, 0.002146, -0.159068, 1.981696, 5.175703, 1.149158e-09, 0.316688, 287.102203, 16.057121, -0.5072, 8, 151.2, 8, f, 1.576, 175.0914, 0.825, null, 2025-04-20, null, 2025-04-20)

Follow the Tastypie documentation on [creating more resources](https://django-tastypie.readthedocs.io/en/latest/tutorial.html#creating-more-resources) to learn how to add a foreign key field that points to another resource. The documentation says:

>You see, you’ll note that not quite all of our data is there. Markedly absent is the `user` field, which is a `ForeignKey` to Django’s `User` model. Tastypie does NOT introspect related data because it has no way to know how you want to represent that data.

## Create a UserResource
The `created_by` and `modified_by` fields are not defined in the `CEC_Module` Django model that the `CECModuleResource` is based on. Therefore, we need to manually add these fields to the resource and point them to another resource where they can get the queryset to get users or the model to create users. Therefore we need to first create a `UserResource`.

```python
from django.contrib.auth.models import User
from tastypie import fields

class UserResource(ModelResource):
    class Meta:
        queryset = User.objects.all()
        excludes = ['email', 'password', 'is_active', 'is_staff', 'is_superuser']
        filtering = {
            'username': ALL,
        }
        allowed_methods = ['get']
```

>Note: The Tastypie documentation explains that the `resource_name` is optional and if not specified, will automatically default to `user` by removing "Resource" from the name and lowering the case.

Now we can add the `created_by` & `modified_by` related fields to the `CECModuleResource` so that Tastypie knows how to reference the user object when creating a `CEC_Module` object via the API.

```python
class CECModuleResource(ModelResource):
    created_by = fields.ForeignKey(UserResource, 'created_by')
    modified_by = fields.ForeignKey(UserResource, 'modified_by')
    class Meta:
        queryset = CEC_Module.objects.all()
```
 The comments in the Tastypie example say it all:
>the first `created_by` is the field name in `CECModuleResource` and the second `"created_by"` is the name of the field in the `CEC_Module` Django model. The `field.ForeignKey(UserResource, ...)` tells Tastypie how to serialize a `user` object for the `created_by` or `modified_by` fields using the `UserResource`.