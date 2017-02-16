This is a home for note taking, prototyping and testing out ideas related to a framework and set of tools for helping teachers to be more efficient and effective in the classroom.

# Project Rationale

## Instructionally Agnostic

Many tools for teachers are designed in such a way that the affordances significantly restrict what kinds of interactions, content, activities, etc. are permissible (the features vs products problem). The goal should be to create a set of tools that allow teachers to be effective in any kind of classroom (which is going to change based on their students, the subject area, their pedagogical beliefs, school goals, language, cultural norms, geographical location and so on). 

## Time based

Everything that teachers do is time based. The tool set should be designed around time allocation during the lesson:

- how much time on x, y, or z? 
- How do I move between activities? 
- What do students do before this and after that? 
- What am I (teacher/student) doing at any given moment?

Tools should seek to minimize the time necessary to create lesson materials.

## Create > Perform > Assess
 
This is my workflow and the workflow of my students. 

- *For me:* Design lesson and make materials > perform the lesson interactively with the students > assess how the lesson performance went and how effective it was for my students and instructional goals. 
- *For my students:* Create my plan for the lesson (goal setting) > engage with the activity > measure how I did and what I can do better next time. 

The toolset must be built around all three elements of this workflow because each of them informs and directly interacts with/modifies the others.

### Create
- time-based organization for lesson planning (eg.Final Cut Pro) with in-app content editing (Google Docs)
- a very large bank of curriculum materials that are automatically tagged with information about usage and performance. 
    - Who created it? 
    - When was it created? 
    - For whom? 
    - What media is associated with it? 
    - What standards are associated with it? 
    - What assessments are associated with it? 
    - What can those assessments tell us about the lesson? 
    - Have the additional materials been added later to make it accessible to english language learners, low readers, etc. ?
- Resources should be universally accessible, discoverable,  and easily forked/modified.
- Existing resources are in static document formats which require you to remake them in a more usable format (word/google docs) and then modify them to your goals and student needs. This is cumbersome, wastes time, and is redundant labor.

### Perform

During lesson performance, there are generally 4 things of concern: time, attention, interactions, and assessments.

#### Time

- see above

#### Attention 
Managing the attention and focus of students to be productive (inherent difficulties introduced by students working at different paces, requires self-modifying lesson) I think would primarily be controlled through my personal interactions with the class and the way in which the time-based elements of the lesson unfold to the student (e.g. an activity may have several steps, progress through the steps should unfold as benchmarks are hit, items completed, information identified, etc.).

#### Interactions 

- How and with whom am I and my students interacting? 
- How can these interactions be shaped more effectively? 

This one is difficult because human interaction is difficult. This is a large piece of why people matter in education: if a student is not emotionally, cognitively, or logistically prepared to learn then they won’t.

##### Examples of managing interactions

- Tom and Joe have a history of producing high quality work, so matching is weighted in their favor. 
- Sam and Sally often fail to finish when working together, so matching is weighted against that pair. 
- Teacher blocks Clark and Rachel from working together due to an argument earlier.

#### Lesson Assessment

During the performance this primarily has to do with assessing the effectiveness of the lesson and modifying the plan as needed. Sometimes a portion of the activity is more difficult than initially thought, so we remove a part/add a scaffold/allot extra time/add sometime else and so on. The ability to make basic modifications to the lesson as it is taking place _must_ be a component of the performance toolset. 

There could also be consensus building assessment elements like flash polls or public quizzes that would fall within the performance toolset. A ton more to say about how we might go about mediating discussion and knowledge sharing at the roomscale.

### Assessment: 

Common conflict about assessments is that they fail to assess what matters and they take too much time away from primary learning tasks, but knowing what your students know and are capable of is a core pillar of effective education. 

Rather than reducing the amount of assessment taking place we need to increase the frequency while reducing the stakes. Don’t give one (or two or three) multi-hour standardized tests to your students. Integrate brief assessments into every lesson and figure out a way to make these assessments credibly reflect the intended competency.

Principally, standardized tests are useful because they are considered trustworthy. Instructors are not believed to be able to credibly assess the knowledge and abilities of their students. 

Could we create a distributed trust network by banking all assessments created by teachers using the system and vet them through use (and, possibly, voting)? Questions and answers that are used more often (implying that they do measure what they intend to measure) would have higher trustworthiness while infrequently used assessment elements would not. In this way, we may avoid some of the common problems with high stakes standardized tests. Students scores are established based on a longitudinal assessment of their ability rather than a mere snapshot. Likewise, teachers have a whole corpus of assessment elements that can be rapidly integrated into their lessons.

# Goals

- to make tools that make the work of a teacher faster, accountable, and extend beyond what they are otherwise able to do.

# Language and Definitions
- *Assessment:* A collection of assessment items intended to assess the current ability of a student.
- *Assessment Item:* The atomic unit of assessment. This is could be a question, either multiple choice or free form response. It could also be a task such as an oral presentation, video assignment, or other project. Each Assessment Item has a value. The value is the total possible score. Using different scores for each item determines the weight of the item relative to other items on the Assessment. Scores are floating point values (how much of the total possible score).
- *Lesson* TODO

# Use Cases

- [Lesson content creation](Lesson-Content-Creation-Use-Cases)
- [Assessment creation](Assessment-Creation-Use-Cases)
- [Lesson planning](Lesson-Planning-Use-Cases)
- [Lesson performance](Lesson-Performance-Use-Cases)
- [Assessment reporting](Assessment-Reporting-Use-Cases)

# Tooling

# Resources and Prior Art
