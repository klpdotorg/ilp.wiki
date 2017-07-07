## Boundary
### GET /api/v:version/boundary/admin1. Returns all admin1(district) boundaries.
Query Params:

Optional Params:
* `school_type` => [all]/primary_school/preschools
* `bbox` => Bounding box to search within e.g. 77.349415,12.822471,77.904224,14.130930
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "http://localhost:8000/api/v1/boundary/admin1s?page=2",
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