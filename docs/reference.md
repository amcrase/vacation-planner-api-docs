---
title: Vacation Planner API Reference
---

# Vacation Planner API Reference

Nov 30, 2026 · Technical writer: Aly Crase · SME: Ainsley Elder

## Overview

The Vacation Planner API stores trips and the places a traveler stayed, ate and visited on them. A trip has accommodations, dining places and activities, each linked to the trip by `tripId`. Use it to record a trip, list everything saved for it, and update or remove records as plans change.

| Convention | Value |
| --- | --- |
| Base URL | `{base_url}`, generally `http://localhost:3000` when the service runs locally |
| Protocol | HTTP, JSON request and response bodies |
| Content type | `application/json` |
| Authentication | None |
| Resource IDs | Integers, assigned by the service and unique within a resource |
| Dates | Strings in `YYYY-MM-DD` format, for example `2022-06-01` |
| Ratings | Strings, for example `"4"`. See [Ratings and prices](#ratings-and-prices) |

## Resources

The API has four resources. Each resource is a collection that you reach at its own path.

| Resource | Path | What it holds |
| --- | --- | --- |
| Trip | `/trip` | A trip to one destination, with dates and an overall rating |
| Accommodation | `/accomodation` | A place the traveler stayed on a trip |
| Dining | `/dining` | A restaurant, bar, bakery or other place the traveler ate or drank at on a trip |
| Activity | `/activity` | A tour, museum, landmark or other activity on a trip |

The path for accommodations is spelled `/accomodation`, with one `m`. Use it exactly as shown.

Accommodation, dining and activity records belong to a trip through the `tripId` field, which holds the `id` of the trip. A trip can have many of each.

### Ratings and prices

- `rating` is a string from `"1"` to `"5"`. The string `"null"` means the place or trip has no rating yet.
- `price` is a string of one to five dollar signs, from `"$"` (cheapest) to `"$$$$$"` (most expensive).

## Trip

A trip to one destination.

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Trip ID. Assigned by the service |
| `country` | string | Country of the destination, for example `France` |
| `city` | string | City of the destination, for example `Paris` |
| `startDate` | string | First day of the trip, `YYYY-MM-DD` |
| `endDate` | string | Last day of the trip, `YYYY-MM-DD` |
| `rating` | string | Overall rating of the trip, `"1"` to `"5"`, or `"null"` |

### List trips

`GET /trip` returns every trip as an array.

```bash
curl {base_url}/trip
```

Response `200 OK`:

```json
[
  {
    "country": "France",
    "city": "Paris",
    "startDate": "2022-06-01",
    "endDate": "2022-06-08",
    "rating": "4",
    "id": 1
  },
  {
    "country": "Japan",
    "city": "Tokyo",
    "startDate": "2027-06-01",
    "endDate": "2022-06-13",
    "rating": "null",
    "id": 2
  },
  {
    "country": "Australia",
    "city": "Melbourne",
    "startDate": "2019-03-20",
    "endDate": "2019-04-04",
    "rating": "3",
    "id": 3
  },
  {
    "country": "USA",
    "city": "New Orleans",
    "startDate": "2018-02-12",
    "endDate": "2018-02-20",
    "rating": "2",
    "id": 4
  }
]
```

To return only some trips, see [Filter, sort and page results](#filter-sort-and-page-results).

### Get a trip

`GET /trip/{id}` returns one trip.

| Path parameter | Type | Description |
| --- | --- | --- |
| `id` | integer | Trip ID, for example `1`. An unknown ID returns `404 Not Found` |

```bash
curl {base_url}/trip/1
```

Response `200 OK`:

```json
{
  "country": "France",
  "city": "Paris",
  "startDate": "2022-06-01",
  "endDate": "2022-06-08",
  "rating": "4",
  "id": 1
}
```

### Add a trip

`POST /trip` creates a trip and returns it with its new `id`. Send the trip fields in the body. Do not send an `id`.

```bash
curl -X POST {base_url}/trip \
  -H 'Content-Type: application/json' \
  -d '{
    "country": "Italy",
    "city": "Rome",
    "startDate": "2025-09-10",
    "endDate": "2025-09-17",
    "rating": "null"
  }'
```

Response `201 Created`:

```json
{
  "country": "Italy",
  "city": "Rome",
  "startDate": "2025-09-10",
  "endDate": "2025-09-17",
  "rating": "null",
  "id": 5
}
```

### Change a trip

| Request | What it does |
| --- | --- |
| `PATCH /trip/{id}` | Changes only the fields you send and keeps the rest |
| `PUT /trip/{id}` | Replaces the whole trip. Fields you leave out are removed |

Both return `200 OK` with the updated trip.

**Example: rate a trip**

```bash
curl -X PATCH {base_url}/trip/2 \
  -H 'Content-Type: application/json' \
  -d '{ "rating": "5" }'
```

Response `200 OK`:

```json
{
  "country": "Japan",
  "city": "Tokyo",
  "startDate": "2027-06-01",
  "endDate": "2022-06-13",
  "rating": "5",
  "id": 2
}
```

### Delete a trip

`DELETE /trip/{id}` removes the trip and returns `200 OK` with an empty object, `{}`.

```bash
curl -X DELETE {base_url}/trip/5
```

## Accommodation

A place the traveler stayed on a trip. The path is `/accomodation`.

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Accommodation ID. Assigned by the service |
| `tripId` | integer | `id` of the trip it belongs to |
| `type` | string | Kind of place, for example `hotel`, `camping` or `airbnb` |
| `name` | string | Name of the place |
| `price` | string | `"$"` to `"$$$$$"` |
| `rating` | string | `"1"` to `"5"`, or `"null"` |

| Request | What it does |
| --- | --- |
| `GET /accomodation` | List every accommodation |
| `GET /accomodation/{id}` | Get one accommodation |
| `POST /accomodation` | Add an accommodation. Send `tripId`, `type`, `name`, `price` and `rating` |
| `PATCH /accomodation/{id}` | Change some fields |
| `PUT /accomodation/{id}` | Replace the whole record |
| `DELETE /accomodation/{id}` | Remove the record |

**Example: get an accommodation**

```bash
curl {base_url}/accomodation/1
```

Response `200 OK`:

```json
{
  "tripId": 1,
  "type": "hotel",
  "name": "Ritz Paris",
  "price": "$$$$$",
  "rating": "5",
  "id": 1
}
```

## Dining

A restaurant, bar, bakery, food truck or other place the traveler ate or drank at on a trip. The path is `/dining`.

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Dining ID. Assigned by the service |
| `tripId` | integer | `id` of the trip it belongs to |
| `type` | string | Kind of place, for example `restaurant`, `bakery`, `bar` or `food truck` |
| `name` | string | Name of the place |
| `price` | string | `"$"` to `"$$$$$"` |
| `rating` | string | `"1"` to `"5"`, or `"null"` |

| Request | What it does |
| --- | --- |
| `GET /dining` | List every dining place |
| `GET /dining/{id}` | Get one dining place |
| `POST /dining` | Add a dining place. Send `tripId`, `type`, `name`, `price` and `rating` |
| `PATCH /dining/{id}` | Change some fields |
| `PUT /dining/{id}` | Replace the whole record |
| `DELETE /dining/{id}` | Remove the record |

**Example: add a dining place to a trip**

```bash
curl -X POST {base_url}/dining \
  -H 'Content-Type: application/json' \
  -d '{
    "tripId": 1,
    "type": "cafe",
    "name": "Café Lumière",
    "price": "$$",
    "rating": "4"
  }'
```

Response `201 Created`:

```json
{
  "tripId": 1,
  "type": "cafe",
  "name": "Café Lumière",
  "price": "$$",
  "rating": "4",
  "id": 9
}
```

## Activity

A tour, museum, landmark or other activity on a trip. The path is `/activity`.

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Activity ID. Assigned by the service |
| `tripId` | integer | `id` of the trip it belongs to |
| `type` | string | Kind of activity, for example `museum`, `tour`, `adventure` or `landmark` |
| `name` | string | Name of the activity |
| `provider` | string | Company that runs it. The string `"null"` means there is no provider |
| `price` | string | `"$"` to `"$$$$$"` |
| `rating` | string | `"1"` to `"5"`, or `"null"` |

| Request | What it does |
| --- | --- |
| `GET /activity` | List every activity |
| `GET /activity/{id}` | Get one activity |
| `POST /activity` | Add an activity. Send `tripId`, `type`, `name`, `provider`, `price` and `rating` |
| `PATCH /activity/{id}` | Change some fields |
| `PUT /activity/{id}` | Replace the whole record |
| `DELETE /activity/{id}` | Remove the record |

**Example: get an activity**

```bash
curl {base_url}/activity/3
```

Response `200 OK`:

```json
{
  "tripId": 3,
  "type": "adventure",
  "name": "Whitewater Kayaking",
  "provider": "Adventure Merchants",
  "price": "$$$",
  "rating": "4",
  "id": 3
}
```

## Get everything saved for a trip

Accommodation, dining and activity records are linked to a trip by `tripId`. There are two ways to list the records for one trip.

**Filter by `tripId`.** Add `tripId` as a query parameter to the resource's path.

```bash
curl '{base_url}/dining?tripId=1'
```

**Use the trip's path.** Add the resource name after the trip's `id`.

```bash
curl {base_url}/trip/1/dining
```

Both return the same array. Response `200 OK` for trip 1:

```json
[
  {
    "tripId": 1,
    "type": "restaurant",
    "name": "La Tour d'Argent",
    "price": "$$$$$",
    "rating": "5",
    "id": 1
  },
  {
    "tripId": 1,
    "type": "bakery",
    "name": "Boulangerie Utopie",
    "price": "$",
    "rating": "5",
    "id": 3
  },
  {
    "tripId": 1,
    "type": "restaurant",
    "name": "Pink Mama",
    "price": "$$",
    "rating": "4",
    "id": 4
  }
]
```

The same two forms work for `accomodation` and `activity`. A trip with no records of that kind returns an empty array, `[]`.

## Filter, sort and page results

Every list request accepts these query parameters. You can combine them.

| Query parameter | Description | Example |
| --- | --- | --- |
| `{field}={value}` | Return records where the field equals the value | `/trip?country=France` |
| `q` | Return records where any field contains the text | `/dining?q=bar` |
| `_sort` | Sort by a field | `/dining?_sort=name` |
| `_order` | `asc` (default) or `desc`, used with `_sort` | `/dining?_sort=name&_order=desc` |
| `_page` | Return one page of results | `/dining?_page=2` |
| `_limit` | Number of records per page | `/dining?_page=2&_limit=3` |

Values in `rating` and `price` are strings, so filter with the string: `/dining?rating=5` returns dining places rated `"5"`.

**Example: dining places for trip 3 rated 5**

```bash
curl '{base_url}/dining?tripId=3&rating=5'
```

Response `200 OK`:

```json
[
  {
    "tripId": 3,
    "type": "bar",
    "name": "Hemingway's Tavern",
    "price": "$$",
    "rating": "5",
    "id": 7
  }
]
```

## Errors

The API uses standard HTTP status codes.

| HTTP status | When it happens |
| --- | --- |
| 200 OK | A read, change or delete succeeded |
| 201 Created | A `POST` created a record |
| 404 Not Found | The path or the record `id` does not exist. The body is an empty object, `{}` |

The API does not validate request bodies. A `POST` or `PUT` with missing fields, wrong types, or a `tripId` that matches no trip is accepted as sent. Check your data before you send it.

## Data notes for the writer

Delete this section before you publish. These are the things I could not confirm from the source data file, and the places where the data looks wrong.

- **Endpoints are inferred.** The source file gives the four collections and their fields. The paths, methods, query parameters, status codes and the unvalidated behavior above assume the service runs as a standard `json-server`, like the To-Do Service. I did not run the service. Check each request in this reference against it before you publish.
- **`"null"` is a string.** In the source file, `rating` is the string `"null"` for the Tokyo trip, its hotel, its restaurant and its tour. `provider` is the string `"null"` for the Louvre and Jackson Square. I described `"null"` as meaning "no rating" and "no provider". Confirm that with Ainsley.
- **Tokyo trip dates.** Trip 2 has `startDate` `2027-06-01` and `endDate` `2022-06-13`. The end is before the start, and the start is in the future. Ask Ainsley whether the start year should be `2022`. The examples show the data as it is.
- **Spelling.** The collection is `accomodation` in the data. The reference matches it and tells readers the spelling. If Ainsley renames it to `accommodation`, change every path here.
- **Ratings and prices are strings.** If Ainsley changes `rating` to a number, update the field tables and examples.
- **Example data.** The Rome trip and Café Lumière are made-up examples. The new IDs (`5` and `9`) assume the source file's four trips and eight dining records.
