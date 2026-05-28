## Dubbele park_events

    SELECT * FROM (SELECT bike_id, count(*) as count FROM park_events WHERE end_time is null GROUP by bike_id) as q1 WHERE q1.count > 1;

