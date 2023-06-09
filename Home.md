## MeetUp Store Shape:

```js
store = {
  session: {
    user: {
      userData
    }
  },
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
      },
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      },
      Venues: [venuesData],
    },
    currentGroups: {
      [groupId]: {
         groupData
      }
    }
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData,
        },
        Venue: {
          venueData,
        },
      },
    },
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
    },
    currentEvents: {
      [eventId]: {
        eventData
      }
    }
  },
  memberships: {
    myMemberships: {
      [membershipId]: {
        membershipData
      }
    },
    groupMemberships: {
      [membershipId]: {
        membershipData
      }
    },
    groupMembers: {
      [memberId]: {
        memberData
      }
    }
  },
  attendances: {
    myAttendances: {
      [attendanceId]: {
        attendanceData
      }
    },
    groupAttendances: {
      [attendanceId]: {
        attendanceData
      }
    },
    groupAttendees: {
      [attendeeId]: {
        attendeeData
      }
    }
  },
  search: {
    results: {
      [resultId]: {
        resultData
      }
    }
  }
};
```
