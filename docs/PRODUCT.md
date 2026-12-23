# Time Keeper: Product Brief

## Goal
A lightweight desktop tool that prompts users at a set interval to record a one-line note of what they worked on, and compiles the notes into a daily log.

## Must Have (v1)
- Pop Up window with size of 535 x 435 pixels with an input box and buttons defined by the user
- The window must pop up every set interval, the default value be 60 minutes
- The input box is where the user will input their work log in one to two sentences maximum of 500 characters
- The buttons on this window should include - Clear, Record buttons below the input text box; Prefill buttons e.g.: Discussion, Coading, Meeting etc
- The input from the user are recorded with timestamp and saved locally such that they are readable and accissable to both humans and computer programs
- Based on the previous inputs of the user, smart suggestions are provided either in the form of Prefill buttons or Text suggested in the input box
- It is mandatory for the user to type and record the work log so that they dont keep on recording the suggestions as it is
- The window must capture work log only in the workig hours window

## Behaviour rules
- The working hours can be different for every individual, however the default can be considered as 9AM to 5PM
- The working days will can be different for every individual, however the default can be considered from Monday to Friday (5 Days)
- Thus the working hours window will be 9AM to 5PM from Monday to Friday
- It is possible the work will continue for more than 60 minutes, thus keeping some context from last logged items can come in handy to provide suggestions
- Prefill buttons can act as a tag that can be used to categorize work into logical groups
- Based on analysis of user inputs, the work items must be tagged so that this metadata is available for providing suggestions

## Out of scope (v1)
- Weekly analysis of the work log
- Support for running this app on Liunx
- Support for running this app on MacOC

## Done means
- Every must-have works on Windows 11 desktop
- Every behaviour rule has a passing test
