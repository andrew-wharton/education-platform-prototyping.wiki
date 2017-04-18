These use cases are related to the creation and modification of Assessment material.

## Overview

## Goals
1. Have an assessment on a particular topic
    1. Search for an existing assessment 

## Use Cases
1. Educator should be able to create an Assessment.

	1. Educator should be able to create a Multiple Choice Question (MCQ).
		1. MCQ should have a question.
		1. MCQ should have at leaest 2 answers.
		1. MCQ should have at least one correct answer.
		
	1. Educator should be able to add a MCQ to an Assessment.
	
		1. Educator should be able to update the question without modifying the original question.
			- Note: This should invlove most likely duplicating/cloning the question and editing, not editing in place, with a link back to the parent question, for the ability to pull in changes.
			
	1. Educator should be able to add metadata about the Assessment or Assessment Item (Question).
		- This may need to be in the form of attributes and tags (tags for metadata that does not require context eg. for search, attributes where the metadata does need context, eg. which standard? etc.) 
		
1. 

1. Student should be able to create an Assessment. *Note: Do we need to provide some sort of assurance that the assessment hasn't been changed in the system after it was submitted? eg. provide a hash of the assessment and answers which is then stored independently of the assessment to provide this integrity check. Since we don't have hard copies of assessment (or do we in fact need hard copies), we need a mechanism for providing trust in the system.*

	1. Student should be able to add answers to the assessment.

## Notes

- A Multiple Choice Test appears to be just a special case of a test with only multiple choice questions.
- Other types of assessment items could included short answer / essay / oral presentation / project / physical artifact etc.

### Example Assessment
- http://www.erlanger.kyschools.us/userfiles/2/Classes/204/tkam%20ch%201-4.pdf?id=309
