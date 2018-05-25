Hi Development Team and Stakeholders,

tc-frontend is the repository for the CSK project. There are essentially three parts: learn pages, practice questions, and quiz questions.

Learn pages introduction content to the learner in reasonable chunks to allow them to scroll through the information. The learner can "scroll" back and forth to re-read the learning content. The end of each learn page loads a practice question.

Practice questions have design rules that help the learner understand and apply the material and to prepare for the quiz. There are four types of questions: multiple choice, choice matrix, highlight and cloze. Highlight is the only question that appears only in the quiz section for this particular content. 
* Each question must be answered 100% correctly for the learner to continue to the next lesson or question.
* When a choice is incorrect, the rationale will give a reason for why it is right or wrong. The learner must proceed through each rationale before they can retry on the practice question.
* Any choices on the practice question answered incorrectly will be cleared and the learn can select new answers for those. 
* Correctly answered choices will be disabled and saved allowing the learner to only focus on the incorrect choices to the question.
* Learners can check their answer again when they have re-selected their responses.

Quiz questions are similar to practice question except there is no ability to submit answers more than a single time. Each quiz question is worth one point. The score section in the nav keeps track of the learner's score. Technically the prototype achieves the score across multiple questions using `localstorage.` The score is reset whenever a learner starts the lesson and/or when the quiz transition is loaded.

Both the practice and quiz questions maintain separate progress indicators within the navigational bar. Technically, the progress is "hardcoded" based on the number of questions this particular content has. Presumably a backend will calculate the progress as needed.

Feel free to reach out to the established slack channel or comment on the code and we can chat.

Thanks,
Tre