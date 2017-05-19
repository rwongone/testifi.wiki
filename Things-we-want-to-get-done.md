# Deployment
* (rwongone): Will refer to http://stackoverflow.com/questions/18496940/how-to-deal-with-persistent-storage-e-g-databases-in-docker to set up the database properly.

# The Model
* An Administrator creates one or more Courses.
    - Each Course has some (course_code, name, description (opt.), link_to_website, link_to_signup).
    - Each Course has many Sections, but could have just one.
    - Each Course should have a Configuration, which sets the default for its Sections, Assignments, and Problems, which are also Configurable.
    - Each Course has many Assignments, which are the same(?) between its Sections.
    - Each Course has many AggregateMetrics.
    - Each Course has many Students. The Students of a Course are the union of the Students in the Course's Sections.
* An Administrator creates one or more Sections. A Section is a conceptual grouping of Students within a Course, which allows for aggregations within those Sections, and separate access controls, if necessary.
    - Each Section has many Students.
    - Each Section has many AggregateMetrics.
* An Administrator creates one or more Assignments.
    - Each Assignment has some (name, description (opt., could be a link to PDF).
    - Each Assignment has many Problems.
    - Each Assignment could be configured to have an extension to its ActiveUntil/DueDate.
* An Administrator creates one or more Problems.
    - Each Problem has some (name, description (opt.), TestSet). Description can include specification of expected input.
    - Each Problem could be configured to have an extension independent of the Assignment.
    - Each Problem has many Runs.
* Each Problem has a TestSet.
    - Each TestSet has some (run_command).
    - Each TestSet has many Tests.
* An Administrator creates one or more **Tests** to add to a TestSet. (TODO (rwongone): flush out what a Test is).
    - Each Test has a (name, submitted_by, test_input, verifier_program, validation_file (opt.)).
    - Need to decide if test_input should be provided as a File, or contents of a file.
    - Need to generalize so that we can do the normal expected vs. program output comparison, as well as testing for properties on output program. Normal equality comparison can be done by a default verifier that references the validation_file for expected output.
* An Administrator creates one or more SpecialExceptions, which are configurations tied to specific Students.
    - Each SpecialException has some (Student, Assignment, ConfigurableProperty). Most likely, this will be used to configure a due date.
* A Student creates one or more Runs. A Run corresponds to one request to execute a Program on a TestSet.
    - Each Run has some (submitted_at, execution_state, completed_at).
    - Each Run has many TestResults.
* When a Test has completed execution as part of a Run, its TestResult belongs to the Run.
    - Each TestResult has some (test_id, passed?, run_time, error_msg, grade).
    - When a Student views a TestResult which corresponds to one of their Runs, they can only see the results for those Tests they have the privilege to access.
* All models that include the Configurable interface have a Configuration.
    - Each Configuration has many ConfigurableProperty.
    - Configurable models could be: Course, Assignment, Problem.
    - Course provides a default that can be overridden by Assignment, which can be overridden by Problem.
* ConfigurableProperty could include:
    - TestSharing, SharedTestVisibility, ActiveUntil/DueDate, AllowedLanguages, EarlyStopping, RunTimeLimit, etc.

# Features
* Conceptual separation of Course > Assignment/Project > Question/Problem
   - (rwongone): I want to recommend being able to create Assignments independently of Problems, and for Assignments to just comprise a set of Problems.
