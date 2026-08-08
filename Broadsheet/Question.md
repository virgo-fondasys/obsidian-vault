What defines a "new day" for the once-per-day reset?

❯ 1. User's local device date
     Use the visitor's own local calendar date (new Date() client-side). Standard, simplest, no timezone library needed. A user in London and one in Sydney each reset at their own midnight.
  2. Australia/Sydney time
     Reset at midnight Sydney time for all users (Broadsheet is an AU publisher). Consistent editorial 'day', but needs luxon/dayjs tz handling and is odd for NZ/overseas readers.
  3. Type something.