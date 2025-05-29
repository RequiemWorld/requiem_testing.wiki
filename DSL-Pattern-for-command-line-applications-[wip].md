# DSL Pattern for command line application

## Premise

The repeated logic for testing a command line application can be extracted into a DSL object which can allow for keeping the test focused on what is supposed to be done to test the application rather than exactly how to do it. The goal of the DSL if nothing else is to make it easy to script scenarios and focus the test cases on what the application does rather than how it does it. The inspiration for this approach is based on the repeated statements by Dave Farley that BDD was actually intended to better describe how to write test cases at the unit level where they should focus on the behavior from the perspective of an external user (i.e. another developer using a function) rather than implementation detail, and with that said... The acceptance test cases at lmax are focused on a [large scale enterprise application](https://youtu.be/s1Y454DTRtg?si=U-dSq7cf3aHfCExl&t=3405) that are supporting an entire business/organization where the technical detail to a lot of pieces is a lesser focus, and because of this difference I've decided to apply pragmatism to writing acceptance tests for the software on this project and have extracted more value out of the pattern. While this pattern is typically a part of the ``TestCase/DSL/Driver/SUT`` architecture, there isn't a need for that kind of indirection for interacting with the application, and this pattern came out of refactoring the code for an acceptance ``TestCase``only architecture almost immediately after writing it and it getting repetitive.

## Concepts - In relation to command line applications
- **Externally verifiable behavior from the perspective of the users**: The externally verifiable behavior of something that is a command line utility is what is created (like a file or directory) or the text that it prints out.
  - The behavior from the perspective of an external user is the output in relation to what they put into it (like the behavior of a function from the perspective of an external user). A scenario can be that they search for JPEG files in a directory and find ones that are in it.
- **Language of the problem domain**: The language of the problem domain is relational to a description of what the utility should be able to do i.e. recursively search a directory for files and print out the paths, along with what it is not supposed to do e.g. print out non-jpeg files like pngs.
- **Automated Definition of Done**: The pragmatic part of an acceptance test is that their purpose is to deem an application fit for release, and provide an automated definition of done for the features, i.e. if the acceptance tests for a feature pass then the feature is done, and if they pass when ran from a production like environment then the binary is fit for release.
- **The DSL should make it easy to script scenarios**: The pragmatic part of the DSL is that it should make it easy to script scenarios, i.e. anything repeatable that is required to do in each test.

### Full Examples of Pattern

This page is dedicated to a mix of the theory behind this and our approach to it for acceptance testing command line applications. These are complete examples of acceptance test base classes, DSL objects, and more architecture in action. Code that is already in this repository will not be featured.

#### Example 1 - JPEG Hunting Application
An example of using the DSL pattern in writing an acceptance test for a command line application. The object takes care of the common task of creating a temporary directory and placing jpeg files in them, as well as 
#### jpeghunt_bdd/dsl.py
```py
import os
import shutil
import tempfile
from pathlib import Path

def _get_sample_file_path(file_name: str):
    file_path = os.path.join(os.path.dirname(__file__), "sample_files", file_name)
    return file_path

class DSLTemporaryDirectory:
    def __init__(self):
        self._temp_dir = tempfile.TemporaryDirectory()
        # ^ will be automatically cleaned up on its own garbage collection

    @property
    def path(self) -> str:
        return self._temp_dir.name

    def get_absolute_path(self, file_name: str) -> str:
        return os.path.join(self._temp_dir.name, file_name)

    def place_a_jpeg_file_in_directory(self, file_name: str):
        shutil.copyfile(_get_sample_file_path("sample.jpeg"), self.get_absolute_path(file_name))

    def place_non_jpeg_file(self, file_name: str):
        # just creates an empty file in this implementation
        Path(self.get_absolute_path(file_name)).touch()

class DSL:
    """
    The purpose of the DSL is to make it easy to script scenarios.
    """

    def make_temporary_directory(self) -> DSLTemporaryDirectory:
        return DSLTemporaryDirectory()

```
#### jpeghunt_bdd/test_case.py
```py
from .dsl import DSL
from requiem_testing.experimental.envparse import StrictEnvironmentParser
from requiem_testing.experimental.framework import parse_command_from_normal_command_string
from requiem_testing.experimental.framework import CommandLineAcceptanceTestCase, CommandLineConfiguration


class JPEGHuntAcceptanceTestCase(CommandLineAcceptanceTestCase):
    dsl: DSL
    def configure_envparse(self, parser: StrictEnvironmentParser) -> None:
        parser.add_argument("start_command_base")

    def configure_test_case(self) -> CommandLineConfiguration:
        self.dsl = DSL()
        start_command_base = parse_command_from_normal_command_string(self.environment_parser.get_arguments()["start_command_base"])
        return CommandLineConfiguration(start_command_base)

    def _create_sample_jpeg_file_in_directory(self, directory: str, file_name: str) -> None:
        raise NotImplementedError
```
#### tests/acceptance/test_directory_search.py
```py
from jpeghunt_bdd.test_case import JPEGHuntAcceptanceTestCase


class TestSearchingDirectoryForJpegPhotos(JPEGHuntAcceptanceTestCase):
    def test_should_print_out_path_to_single_jpeg_file_in_given_directory(self):
        temp_directory = self.dsl.make_temporary_directory()
        temp_directory.place_a_jpeg_file_in_directory("file_one.jpeg")

    def test_should_print_out_paths_to_multiple_jpeg_files_in_given_directory(self):
        temp_directory = self.dsl.make_temporary_directory()
        temp_directory.place_a_jpeg_file_in_directory("file_one.jpeg")
        temp_directory.place_a_jpeg_file_in_directory("file_two.jpeg")
        execution_result = self.execute([temp_directory.path])
        execution_result.assert_has_line(temp_directory.get_absolute_path("file_one.jpeg"))
        execution_result.assert_has_line(temp_directory.get_absolute_path("file_two.jpeg"))
        execution_result.assert_has_exact_number_of_lines(2)
```
#### jpeghunt.py
```py
import sys
from pathlib import Path

def has_jpeg_signature(file_path: str | Path) -> bool:
    with open(file_path, "rb") as f:
        first_three_bytes = f.read(3)
        return first_three_bytes == b"\xff\xd8\xff"

search_directory = Path(sys.argv[1])
for filepath in search_directory.glob("*"):
    if has_jpeg_signature(filepath):
        print(filepath)
```
### tox.ini
```
[testenv]
basepython = python3.13

[testenv:acceptance-python]
deps =
    pytest
    -r requirements.txt
    -r requirements.testing.txt
commands =
    pytest tests/acceptance/
set_env =
    start_command_base={envpython} jpeghunt.py
```
## Summary - Main

The purpose of this page is to illustrate the simplest & most inherently technically focused application of an acceptance test, using a variation of this specific internal DSL pattern. Any repeatable behavior can be extracted into the DSL. I've written this because even though this deviates from having other layers, the introduction of a DSL is quick and makes it easy to write acceptance test cases. Any cleanup can be added to the DSL object, in this case because this is python tempfile.TemporaryDirectory will get automatically cleaned upon garbage collection. 

- The approach I've taken/will be taking is that when the acceptance test is more technical, the DSL should be from the perspective of someone who would manually test the application. The approach to manually testing a utility for searching a directory for JPEG files would be creating a directory, placing a jpeg file in it, executing the program with a path to that directory and verifying that the path to the JPEG file entered into it is shown there. 
  - Someone testing the application would have to create a temporary directory and then clean it up after -> The functionality of creating a temporary directory is extracted into the DSL, cleanup will after there in.
    - They would have to place a JPEG file into the directory for their test. 

## Summary - Deviation

We are in the very early stages of working out our approach for writing acceptance tests for any application on the project, and a command line utility is what I've chosen to work out pragmatism and work out stuff that isn't shown in the [material published by people from lmax](https://technology.lmax.com/series/testinglmax/). For documentation sake I'm writing out how this deviates from their approach but is also in line with other principles related to continuous delivery/acceptance testing. For our sake: The DSL is about automation and handling detail.

- **Our DSL pattern isn't string based**: This DSL uses keyword arguments instead of positional ones and strings. The DSL at lmax which [can be found fully described here](https://github.com/LMAX-Exchange/Simple-DSL) is meant to make it practical to write test cases clearly in Java. Python has keyword arguments and in more modern examples shown by Dave Farley where he has shown snippets from python these are used instead.
  - The main principle is that the DSL should allow for precision where precision is needed while leaving out detail where it is not, for example, when registering an account somewhere the account may require an ``email, password, username, phone number, etc`` and when only the username is relevant to the test it would allow for specifying **specifically** the username and leaving out the rest having them filled in.
  - Since in Java there are only positional arguments, the only way to achieve this is by allowing passing in an unlimited amount of strings and then processing them after\*. Python has keyword arguments and these details can be passed in anywhere in the function and have defaults so we don't need to do that.
- **Our test cases start up the application**: The test cases at lmax assume that the system under test is already running. A description of our approach and understanding of this issue more generally can be found elsewhere. **The important thing is**: A command line utility is an application where it **has** to be started in each test case with different arguments to confirm the behavior.
   - A principle is: The test cases should be reusable as the application changes. For our purposes the channel of communication with a command line application for the most part is always going to be the arguments **or** environment variables. A change to the application would be the rewrite in another language, a renaming of the executable, and stuff of that nature. 
- **Our DSL is focused on automation**: As far as I am aware we will be among (if not **the) first to use this approach publicly. What is a good approach to crafting a DSL for a command line application is not yet known and not our immediate priority. Automation and making it easy to script scenarios regardless to technical detail involved is, and a script of steps that someone could take manually seems understandable enough to me.
- **We don't do production like environments with their kind of precision**: The precision of a production like environment to assure quality is higher than we are pragmatically going for at this time. A production like environment for a command line utility is running it on the exact operating system version it is supposed to work on e.g. Windows 11 if supposed to be compatible and not just on 10. 
  - We might change our stance in some areas in the future but our current idea is that for server software, running it in docker is good enough to assure that it will work in production, and that for a command line utility a test on one windows version such as server is enough.
