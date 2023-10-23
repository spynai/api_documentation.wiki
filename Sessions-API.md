# Introduction 

You can interact with the Fit Hub API through HTTP requests from any language to get raw user session activity data. 

## User Session Data

Use the following endpoint to retrieve a list of user sessions sorted in descending order by start times.

Endpoint: POST https://us-central1-chat-6f260.cloudfunctions.net/corporateUserSessions


## Request Body

```javascript
{
    "page": 1, // enable pagination
    "limit": 10, // enable pagination
    "email": "user@example.com",
    "companyKey": "your_company_key",
    "companySecret": "your_company_secret",
    "filterEndTime": "2023-10-23T00:00:00.000Z", // Javascript Date Object
    "filterStartTime": "2023-10-22T00:00:00.000Z" // Javascript Date Object
}
```

Use the page and limit parameters to paginate the request and optimize front-end performance.
Use the filterEndTime and filterStartTime to filter user sessions between particular UTC timestamps.

## Returns

```javascript
{
    data: Session[], // list of user session objects
    success: boolean,
    error: string | null,
}
```

## Session Object

```javascript
{
    endTime: Date;
    startTime: Date;
    status: 'Completed' | 'Incomplete';
    percentComplete: number; // percentage of session completed by the user
    contentDuration: number; // actual content duration, in minutes
    sessionDuration: number; // time spent by the user, in minutes
    sessionType: 'Workout' | 'Meditation' | 'Flexibility' | 'Yoga';
    workout: {
        id: string;
        name: string;
        collectionName: string;
    };
    sessionId?: string | null;
}

{
    "endTime": "2023-10-23T10:00:00.000Z",
    "startTime": "2023-10-23T09:00:00.000Z",
    "status": "Ended", // 'Ended' | 'Incomplete' | 'Started'
    "percentComplete": 75,
    "contentDuration": 30, // in minutes
    "sessionDuration": 60, // in minutes
    "sessionType": "Workout", // 'Workout' | 'Meditation' | 'Flexibility' | 'Yoga'
    "workout": {
        "id": "workout_id",
        "name": "Workout Name",
        "collectionName": "Collection Name"
    },
    "sessionId": "session_id" // string or null
}

```

The sessionType enum describes the type of content the user engaged with in that particular session.

Status indicates the state of the logged session. 'Completed' indicates that the session was completed. 'Incomplete' indicates that the user exited the session before completing it.

## Example Usage

`curl  -H 'Content-Type: application/json' -X POST -d '{"data": { "email": "", "companyKey": "", "companySecret": "" }}' 'https://us-central1-chat-6f260.cloudfunctions.net/corporateUserSessions'`


<b>Note:</b> `companyKey` and `companySecret` are the private api key and api secret provided to your organization.
