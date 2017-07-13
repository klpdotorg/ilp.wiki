## Boundary
### GET /api/v:version/boundary/admin1s. Returns all admin1(district) boundaries.
Query Params:
* `school_type` => [all]/primary_school/preschools
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin1s?page=2",
    "previous": null,
    "features": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "district",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin1s](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L109), [KLPListAPIView](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/common/views.py#L25), [BoundarySerializer](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/serializers.py#L22), [URL.py](https://github.com/klpdotorg/dubdubdub/blob/develop/dubdubdub/api_urls.py#L104)


### GET /api/v:version/boundary/admin1/:id/admin2. Returns all admin2(block) boundaries in the district.
Query Params:
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin1/:id/admin2/?page=2",
    "previous": null,
    "features": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "block",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin2sInsideAdmin1](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L146)


### GET /api/v:version/boundary/admin1/:id/admin3. Returns all admin3(cluster) boundaries in the district.
Query Params:
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin1/:id/admin3/?page=2",
    "previous": null,
    "features": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "cluster",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin3sInsideAdmin1](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L169)


### GET  /api/v:version/boundary/admin2s. Returns all admin2(block).
Query Params:
* `school_type` => [all]/primary_school/preschools
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin2s?page=2",
    "previous": null,
    "features": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "block",
            "school_type": :institute_type,
            "parent": {
                "id": :boundary_parent_id,
                "name": :boundary_parent_name,
                "dise_slug": :boundary_parent_dise_slug,
                "type": "district",
                "school_type": :institute_type,
                "status": :boundary_status
            }
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin2s](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L189)


### GET /api/v:version/boundary/admin2/:id/admin3. Returns all admin3(cluster) boundaries in the block.
Query Params:
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin2/:id/admin3/?page=2",
    "previous": null,
    "features": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "cluster",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin3sInsideAdmin2](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L227)


### GET /api/v:version/boundary/admin3s. Returns all admin1(district) boundaries.
Query Params:
* `school_type` => [all]/primary_school/preschools
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin3s?page=2",
    "previous": null,
    "features": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "district",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin3s](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L242)


## School
### GET GET /api/v:version/schools/list. Returns 50 school name and IDs. Paginated.
Query Params:
* `geometry` => [no]/yes
* `school_type` => preschools/primaryschools/[both]
* `admin1, admin2, admin3` => :adminX_id (Default: '')
* `partner_id` => :partner_id (Default: '')
* `academic_year` => :academic_year (Default: settings.DEFAULT_ACADEMIC_YEAR)
* `programmes` => :programme_ids (seperated by commas)

Response struct:
```
{
    "count": :institution_count,
    "next": "http://localhost:8000/api/v1/schools/list/page=2",
    "previous": null,
    "features": [
        {
            "id": :institution_id,
            "name": :institution_name,
            "boundary": {
                "id": :boundary_id,
                "name": :boundary_name,
                "dise_slug": :boundary_dise_slug,
                "type": "cluster",
                "school_type": :institute_type,
                "status": :boundary_status
            },
            "admin1": :institution_admin1(district),
            "admin2": :institution_admin2(block),
            "admin3": :institution_admin3(cluster),
            "address_full": :institution_address,
            "dise_info": "", #TODO
            "type": {
                "id": :institute_type_id,
                "name": :institute_type
            },
            "meeting_reports": []
        },
        ...
    ]
}

When geometry=yes

{
    "count": :institute_count,
    "next": "http://localhost:8000/api/v1/schools/list/?geometry=yes&page=2",
    "previous": null,
    "type": "FeatureCollection",
    "features": [
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    75.4726025,
                    16.1007215
                ]
            },
            "type": "Feature",
            "properties": {
                "id": :institution_id,
                "name": :institution_name,
                "boundary": {
                    "id": :boundary_id,
                    "name": :boundary_name,
                    "dise_slug": :boundary_dise_slug,
                    "type": "cluster",
                    "school_type": :institute_type,
                    "status": :boundary_status
                },
                "admin1": :institution_admin1(district),
                "admin2": :institution_admin2(block),
                "admin3": :institution_admin3(cluster),
                "address_full": :institution_address,
                "dise_info": "", #TODO
                "type": {
                    "id": :institute_type_id,
                    "name": :institute_type
                },
                "meeting_reports": []
            }
        },
        ...
    ]     
}
```