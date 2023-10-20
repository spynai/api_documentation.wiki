# User Metrics

Following endpoint allows you to retrieve aggregate user statistics on their performed activity grouped by sessions done Last Week, Last Month and All Time.

`POST https://us-central1-chat-6f260.cloudfunctions.net/corporateUserStats`

## Request Body

```javascript
{
    email: string;
    companyKey: string;
    companySecret: string;
    contentState?: 'All' | 'Ended';
}
```

- `contentState` indicates whether to perform aggregation over all started or only completed sessions.

## Returns

```javascript
{
	data: Stats, // returned stats object body 
	error: string | null,
	success: boolean
}
```

### Stats Object

```javascript
{
    fitnessStats: [
    {
        label: "Last Week", // aggregation time frame
        sessions:, // number of sessions either completed or started based on input query
        duration:, // total session duration
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }],
    flexibilityStats: [
    {
       label: "Last Week",
       sessions:,
       duration:,
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }],
    meditationStats: [
    {
       label: "Last Week",
       sessions:,
       duration:,
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }],
    yogaStats: [
    {
       label: "Last Week",
       sessions:,
       duration:,
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }]
}
```

# Corporate Metrics

Following endpoint can be used to query the metrics at an organization level and retrieve data of how you as a company fared within the same time frames. The returned response object structure remains the same when accessing this endpoint.

`POST https://us-central1-chat-6f260.cloudfunctions.net/corporateStats`

## Request Body

```javascript
{
    email: string;
    companyKey: string;
    companySecret: string;
    subOrganizationId?: string;
    contentState?: 'All' | 'Ended';
}
```

- `contentState` indicates whether to perform aggregation over all started or only completed sessions.

- Provide a `subOrganizationId` if the aggregate is to be performed at an organization level otherwise the stats are returned for the entire company.

## Returns

```javascript
{
	data: Stats, // returned stats object body 
	error: string | null,
	success: boolean
}
```

### Stats Object

```javascript
{
    fitnessStats: [
    {
        label: "Last Week", // aggregation time frame
        sessions:, // number of sessions either completed or started based on input query
        duration:, // total session duration
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }],
    flexibilityStats: [
    {
       label: "Last Week",
       sessions:,
       duration:,
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }],
    meditationStats: [
    {
       label: "Last Week",
       sessions:,
       duration:,
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }],
    yogaStats: [
    {
       label: "Last Week",
       sessions:,
       duration:,
    },
    {
       label: "Last Month",
       sessions:,
       duration:,
    },
    {
       label: "All Time",
       sessions:,
       duration:,
    }]
}
```

# User Streaks

`POST https://us-central1-chat-6f260.cloudfunctions.net/corporateUserStreaks`

## Request Body

```javascript
{
    email: string;
    companyKey: string;
    companySecret: string;
}
```

## Returns

```javascript
{
	data: Streaks, // returned streaks object body 
	error: string | null,
	success: boolean
}
```

### Streaks Object

```javascript
[
    {
       label: "Current Streak",
       current: number, // current streak of user active days
       best: number, // best all time streak of user active days
    },
    {
       label: "In last 7 days",
       current: number, // user active days in last 7 days
       best: 7,
    },
    {
       label: "In last 30 days",
       current: number, // user active days in last 30 days
       best: 30,
    },
]
```

<b>Note:</b> `companyKey` and `companySecret` are the private api key and api secret provided to your organization.