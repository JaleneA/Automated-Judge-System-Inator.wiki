Hey Hey, Jalene Armstrong here ~
> In light of recent dishonest academic activity in our course, our lecture included an additional requirement for the wiki documentation, and that is to display a code progression log of sorts, as the main programmer I'll document this section and display my code progression in the format of a timeline of events. A more detailed documentation exists with screenshots, but this shall be preserved for the instructors gaze only.
***

# Timeline Of Events

## October 15th

* Created Project Repository, named it “Automated Judge System-Inator”


## October 26th

* Until this time, the repository was completely empty, on this day I committed the basic Maven files that came from making a Maven project and tried out code logic that unzips zipped folders, since at the time that was something I was confused about.

## November 6th

[Activity 2: Implementation](https://github.com/JaleneA/Automated-Judge-System-Inator/commit/34ce7020db9ceb150a08261725edd21e7bf3a5d9)

* _“My version of the Automated-Judge-System-Inator Implementation, includes; Unzipping a zipped folder and extracting relevant files, automatically running the JUnit tests in main (upon running App.java), documentation of Pass and Fail results, PDF Generation displaying results. Currently utilizes the Proxy and Observer design patterns, adherence to SOLID principles still need to be verified, coverage tests still needs to be accounted for.”_

## November 7th

I emailed Dr. Mohammed several questions on areas I was confused about, those questions included:

1. In reference to figure 5, is it okay that my tests are in main like this? The only reason I had it there from the start is because App.java can't reach those test files unless they're in the main folder. 

2. In reference to figure 6, having the test folder empty is uncomfortable haha, is this where we're supposed to have the test suite for evaluation of the system performance? And is this only supposed to be run manually not automatically along with testing a student submission? 

3. Where are we to have a folder for students? In main? And would that only have the generated PDF? 

4. In reference to figure 9, is it okay to not have a scope defined? Since my App.java and other files uses org.junit imports. 

5. Are the chosen design patterns used properly and fit-well for its purpose?

* And ended the email with stating that’ll I’ll be meeting her in-person for her office hours to ask more code-specific questions, which occurred the next day.

* That same day, I planned to type up a Progress Log documentation for my team members to be up-to-speed with the progression of the code, so I created a google doc, and after sending the email I populated it.
* [Activity 02 - Documentation](https://docs.google.com/document/d/1HHd-bjA545MWYcZ63CjhJrF0b42yfw0xhSxC6vcVNxU/edit?usp=sharing)

## November 8th

On Fridays, my first lecture is @9am for Human-Computer Interaction, but I planned to attend office hours early with Dr. Mohammed instead, so I sat waiting outside DCIT, until she arrived and joined me on the bench. After going through all the questions I asked via email and more, I added her commentary to the [Documentation Log](https://docs.google.com/document/d/1HHd-bjA545MWYcZ63CjhJrF0b42yfw0xhSxC6vcVNxU/edit?usp=sharing).

### Miss’ Comments
> * Had no problems with the current layout of the files.
> * Suggested to use the Template pattern for handling the zipped folders.
> * Said we can use another pattern to make the code in group12 folder cleaner (if we want).
> * Said the original files can be promptly deleted within the run, the person doesn’t need to see the original files at all.
> * Said the student folder with the grades and feedback can be placed anywhere, just state clearly where it’s expected to be.
> * Said the tests are good to be in main (its where its supposed to be).
> * Said the only files to be in the test folder is the system evaluation code.

The day after (November 9th), I implemented two of miss’ suggestions/instructions, specifically bullet point #2 and #4.

## November 9th
1. [Implemented Template pattern for ZipExtracting](https://github.com/JaleneA/Automated-Judge-System-Inator/commit/6151ef33638d80673407bd865a10a635f5f94f93)

2. [Extracted files are now immediately deleted after use](https://github.com/JaleneA/Automated-Judge-System-Inator/commit/39181884a28815878e074eae3d7977f0983177e7)

## November 10-11th

* With limited sleep, I committed to pushing development to completion. I ran into a frustrating roadblock on the 10th, which is the reason why there are no commits on that day.

* Later in the day, I was still having the same issue, but had settled on a solution to use the Factory design pattern (which is currently present in the code).

* But after I succeeded, my first commit on the 11th, was passionately written, starting my message with an expression of relief and joy.

* After “pulling” the structural tests Ronaldo wrote: ["Pulled" test code from Test files in walker-branch](https://github.com/JaleneA/Automated-Judge-System-Inator/commit/1d3b29dc1ad59d1dbfda3515984a773af1beae09), adjusting it to use the Proxies and running it, some tests failed, and so I documented each and every one of them so I could attempt to fix later. Which was also  documentation in the .txt file: [Failing Tests To Check.txt](https://drive.google.com/file/d/1IsRwRQkqeIB7uT0ukzInt5Gp1Kzn8QJX/view?usp=sharing)

* My final commit was a clean up for all the tests that actually worked well and design of the generated PDF.

* The repository was made public the morning of Submission day.