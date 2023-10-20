With Fit Hub API you can access raw user session data to aggregate metrics on user activity.

# User Session Data

`POST https://us-central1-chat-6f260.cloudfunctions.net/corporateUserSessions`

Retrieve a list of user sessions sorted in descending order by start times.

## Request Body

```javascript
{
    page?: number // enable pagination
    limit?: number // enable pagination
    email: string;
    companyKey: string;
    companySecret: string;
    filterEndTime?: Date // Javascript Date Object
    filterStartTime?: Date // Javascript Date Object
}
```

- Use the page and limit parameters to paginate the request and optimize front end performance.

- Use the filterEndTime and filterStartTime to filter user sessions between particular UTC timestamps.

## Returns

```javascript
{
    data: Session[], // list of user session objects
    success: boolean,
    error: string | null,
}
```

### Session Object

```javascript
{
    endTime: Date;
    startTime: Date;
    status: 'Ended' | 'Incomplete' | 'Started';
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
```

- The session type enum describes the type of content user did in that particular session.

- Status indicates the state of the logged session: 'Ended' indicates that the session was completed, 'Started' indicates that the session was started but discarded due to an unknown user action and 'Incomplete' indicates that the user exited the session before completing it.

## Exampled Usage

`curl  -H 'Content-Type: application/json' -X POST -d '{"data": { "email": "", "companyKey": "", "companySecret": "" }}' 'https://us-central1-chat-6f260.cloudfunctions.net/corporateUserSessions'`


<b>Note:</b> `companyKey` and `companySecret` are the private api key and api secret provided to your organization.
