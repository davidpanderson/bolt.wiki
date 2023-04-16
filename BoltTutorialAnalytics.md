# Bolt Tutorial, Part III: Analytics

## Experiments

Suppose you have two alternative lessons for a given concept.
Which is better?
Or is each better for an identifiable subset of students?
To investigate, create an **experiment**
in which students are randomly shown one lesson or the other,
and then perform the same exercise.

The random selection of lesson is accomplished using a new
Bolt control structure, **select**:
```
function my_rand($student, $unit) {
    return rand();
}

select(
    name('Conifer/deciduous alternative'),
    valuator('my_rand'),
    lesson(
        filename('conifer_decid.php')
    ),
    lesson(
        filename('conifer_decid2.php')
    )
)
```

The **select** takes a 'valuator' function (in this case, random)
and a set of units.
It shows the unit for which the valuator function has the largest value.

To see this in action, create a new course with short name "conifer3".
The course document is
[here](source:bolt_examples/inc/conifer3.inc).
Note that the **select** is followed by an exercise set.

## Lesson comparison

After a number of students have passed through the experiment,
you may have enough data to conclude something about your lessons.
To see how this works, go to the course Control Panel and click Experiments.

You will be asked to choose a **select** unit and an **exercise_set** unit
(in this case there are only one of each).

Next you will be asked about "data snaphots".
A data snapshot is a "snapshot" of the contents of your course's database,
for the units you have selected, over some time interval.

Initially, you will see "insufficient data".
For purposes of demonstration, let's run a script that generates
synthetic data.
Edit ~/projects/test/html/ops/bolt_datagen.php and set
```
$clear_course_data = false;
$generate_compare_data = true;
$generate_map_data = false;
```
Then run the script:
```
cd ~/projects/test/html/ops
php bolt_datagen.php
```

Go back and generate a new data snapshot.
Now the lesson comparison will look like this:

![nolink](compare.png)


The graphs show, for each alternative lesson,
the 90% confidence interval for the mean of the exercise score
after that lesson was selected.
If (as is the case here) one interval is entirely higher than another,
it means that lesson was more effective.

Now suppose you want to investigate the effect of student gender -
e.g., whether the lessons have different effectiveness for males and females.
Under "Break down by", select Sex, and click OK.
You'll now see a comparison broken down by sex:


![nolink](compare2.png)


In addition to breaking down the results by sex or age,
you can also filter the results,
i.e. to show only results for a particular subset of students.
For example, if you select "Female" under "Filter by",
and "Age" under "Break down by", you will see the results for female students,
broken down by age.

## Traffic maps

Bolt provides another analytic tool called "traffic maps".
Traffic maps give you a high-level view of the flow of students
through your course.
You can see whether they're spending lots of time,
where they're dropping out,
and where they're scoring too high or low on exercises.

To see this in action, generate some synthetic data.
Edit the bolt_datagen.php script:
```
$clear_course_data = false;
$generate_compare_data = true;
$generate_map_data = true;
```
and run it.

Then go to the Bolt Admin page, and select Course Map for this course.
You'll see something like:

![nolink](map.png)


This shows your course in outline form.
For each lesson and exercise you can see

* How many times it was viewed
* The breakdown of outcomes:
  * Green: the student clicked the Next button
  * Yellow: the student clicked a button other than Next
  * Red: the student didn't click anything (i.e. they left the course at this point).
* The average time spent on the item.

For exercises and exercise sets, the map shows the average score.

As with the experiment analyzer, you can break down or filter the results
according to any student attribute.

[Continue to Attributes and adaptation](BoltTutorialAdapt)
