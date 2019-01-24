## Documentation

See [Garoon REST API docs](https://developer.cybozu.io/hc/ja/articles/360000503306) for the query parameters.

First, create a client.

`subdomain` is the subdomain of `.cybozu.com`.

```go
c, err := garoon.NewClient("subdomain", "user", "password")
```

* [Schedules](#schedules)
* [Users, Organizations](#users-organizations)
* [Notifications](#notifications)

### Schedules

#### FindEvent

`FindEvent` returns 1 event by ID.

```go
ev, err := c.FindEvent("123")
```

#### SearchEvents

`SearchEvents` returns `EventPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}
v.Add("keyword", "foo")
v.Add("rangeStart", "2019-01-06T10:00:00+09:00")

pager, err := c.SearchEvents(v)
```

#### CreateEvent

`CreateEvent` registers and returns a new event.

```go
ev := garoon.Event{}
ev.Subject = "Something funny"
ev.EventType = "REGULAR"
ev.Start = garoon.Time{
        DateTime: time.Date(2019, 1, 6, 9, 0, 0, 0, time.Local),
        TimeZone: "Asia/Tokyo",
}
ev.End = garoon.Time{
        DateTime: time.Date(2019, 1, 6, 9, 30, 0, 0, time.Local),
        TimeZone: "Asia/Tokyo",
}
attendee := garoon.Attendee{}
attendee.ID = "940"
attendee.Type = "USER"
ev.Attendees = append(ev.Attendees, attendee)

newEv, err := garoonClient.CreateEvent(&ev)
```

#### UpdateEvent

`UpdateEvent` updates and returns the event.

```go
ev.Subject = "Rescheduled"
ev.Start = garoon.Time{
        DateTime: time.Date(2019, 1, 13, 9, 0, 0, 0, time.Local),
        TimeZone: "Asia/Tokyo",
}
ev.End = garoon.Time{
        DateTime: time.Date(2019, 1, 13, 9, 30, 0, 0, time.Local),
        TimeZone: "Asia/Tokyo",
}

newEv, err := garoonClient.UpdateEvent(&ev)
```

#### DeleteEvent

`DeleteEvent` deletes the event.

```go
err := c.DeleteEvent("123")
```

### SearchAvailableTimes

`SearchAvailableTimes` returns `AvailableTimePager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

```go
attendee := garoon.Attendee{}
attendee.ID = "940"
attendee.Type = "USER"

d := garoon.DateTimePeriod{}
d.Start = time.Date(2019, 1, 6, 9, 0, 0, 0, time.Local)
d.End = time.Date(2019, 1, 6, 10, 30, 0, 0, time.Local)

f := garoon.Facility{}
f.ID = "45"

p := garoon.AvailableTimeParameter{}
p.Attendees = append(p.Attendees, attendee)
p.TimeRanges = append(p.TimeRanges, d)
p.TimeInterval = "30"
p.Facilities = append(p.Facilities, f)
p.FacilitySearchCondition = "OR"

pager, err := garoonClient.SearchAvailableTimes(&p)
```

#### GetFacilities

`GetFacilities` returns `FacilityPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}
v.Add("name", "foo")

pager, err := c.GetFacilities(v)
```

#### GetFacilityGroups

`GetFacilityGroups` returns `FacilityGroupPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}

pager, err := c.GetFacilityGroups(v)
```

#### GetFacilitiesByFacilityGroup

`GetFacilitiesByFacilityGroup` returns `FacilityPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}

pager, err := c.GetFacilitiesByFacilityGroup("123", v)
```

### Users, Organizations

#### SearchUsers

`SearchUsers` returns `UserPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}
v.Add("name", "foo")

pager, err := c.SearchUsers(v)
```

#### GetUsersByOrganization

`GetUsersByOrganization` returns `UserPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}

pager, err := c.GetUsersByOrganization("2817", v)
```

#### GetOrganizations

`GetOrganizations` returns `OrganizationPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}
v.Add("name", "foo")

pager, err := c.GetOrganizations(v)
```

### Notifications

#### GetNotificationItems

`GetNotificationItems` returns `NotificationItemPager`. See [pager.go](https://github.com/otoyo/garoon/blob/master/pager.go) for details.

Import `net/url` for parameters.

```go
import "net/url"
```

```go
v := url.Values{}

pager, err := c.GetNotificationItems(v)
```