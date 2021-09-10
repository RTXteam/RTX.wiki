# Updating the workflow operations that ARAX knows about

 1. Manually update implemented operations in [OA3 ARAX yaml](https://github.com/RTXteam/RTX/blob/master/code/UI/OpenAPI/python-flask-server/RTX_OA3_TRAPI1.2_ARAX.yaml#L25-L39)
 2. Run [workflow2yaml.py](https://github.com/RTXteam/RTX/blob/master/code/UI/OpenAPI/python-flask-server/workflow2yaml.py) and look at printed output
 3. copy printed output to [OA3 ARAX yaml](https://github.com/RTXteam/RTX/blob/master/code/UI/OpenAPI/python-flask-server/RTX_OA3_TRAPI1.2_ARAX.yaml)
 4. Do this in both the [query section](https://github.com/RTXteam/RTX/blob/318054a7989059527c4f257cb8cb9c00494e4bac/code/UI/OpenAPI/python-flask-server/RTX_OA3_TRAPI1.2_ARAX.yaml#L405-L430), [async query section](https://github.com/RTXteam/RTX/blob/318054a7989059527c4f257cb8cb9c00494e4bac/code/UI/OpenAPI/python-flask-server/RTX_OA3_TRAPI1.2_ARAX.yaml#L525-L550), and [response section](https://github.com/RTXteam/RTX/blob/318054a7989059527c4f257cb8cb9c00494e4bac/code/UI/OpenAPI/python-flask-server/RTX_OA3_TRAPI1.2_ARAX.yaml#L595-L620)
 5. $defs -> components/schema
 6. copy other workflow printed output: Everything after Components: schema: then paste at the bottom of the file replacing what is already there
 7. Copy all the above changes into openapi/openapi.yaml
 8. Run the replaceall for each endpoint as the user rt:
```
cd ../../UI/OpenAPI/python-flask-server
cd openapi_server/openapi
mv openapi.yaml openapi.yaml-prev1
git pull
replaceall.pl 'arax.ncats.io/' 'arax.ncats.io/devED/' openapi.yaml
```
 9. restart each endpoint and check it is updated in swagger ui