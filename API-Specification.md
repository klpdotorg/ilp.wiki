## Boundary
### GET /api/v:version/boundary/admin1s. Returns all admin1(district) boundaries.
Query Params:

Optional Params:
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
            "school_type": :boundary_type,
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

Optional Params:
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
            "school_type": :boundary_type,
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

Optional Params:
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
            "school_type": :boundary_type,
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

Optional Params:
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
            "school_type": :boundary_type,
            "parent": {
                "id": :boundary_parent_id,
                "name": :boundary_parent_name,
                "dise_slug": :boundary_parent_dise_slug,
                "type": "district",
                "school_type": :boundary_parent_type,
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

Optional Params:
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
            "school_type": :boundary_type,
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

Optional Params:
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
            "school_type": :boundary_type,
            "status": :boundary_status
        },
        ...
    ]
}
```
Some reference to KLP codebase:
* [Admin3s](https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/boundary.py#L242)