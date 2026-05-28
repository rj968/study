# CMake → build system generator (handles compilation configuration)
# gdb → actual debugger
# cppdbg → VS Code interface that talks to GDB

# CML = CMakeLists

# First start with a CMakeLists.txt file in the root dir of your project
# Second run "cmake -B build" to make a build dir in the current dir for cmake to use
# if you want you can specify the generator to use by adding "-G generator_name[ex ninja]"
# Third use "cmake --build build" to build the current file with only 1 build conf
# if there are multiple then specify the like this "build --build build --config Debug"
# and use them like ./build/programName or ./build/Debug/programName for multi confs

# cmake_minimum_requierd() Specifies the version of cmake the project should use
cmake_minimum_required(VERSION 3.23)
# project() informs CMake that what follows is the description of a distinct
# software project of a given name (as opposed to a shell-like script)
# which could be anything but we have used MyProjectName.
# When CMake sees the project() command it performs various checks
# to ensure the environment is suitable for building software
project(MyProjectName)
# add_executable() adds a target with the properties we specify in target_sources()
# the name should be files you want to compile
add_executable(MyProgram)
# target_sources() adds the properties we specify to the target we specify
# you mostly want to use PRIVATE for these properties as this tells cmake
# that these files won't be inherited which in most cases they won't be
target_sources(MyProgram
    PRIVATE
        test.cxx
)
# add_library() works exactly like add_executable but for libraries
# the public keyword allows the consumer to "see" the library's header files
# FILE_SET is a collection of files described as a single unit
# FILE_SET <name> is the name of the FILE_SET.
# TYPE <type> is the kind of files we are describing ie HEADERS, MODULES, etc.
# BASE_DIRS is the "base" locations for the files.
# FILES is the list of files, same as with the implementation sources list earlier.
add_library(MyLibrary
    PRIVATE
        library_implementation.cxx
        
    PUBLIC
        FILE_SET myHeaders # use name as HEADERS to avoid explicitly mentioning type
        TYPE HEADERS
        BASE_DIRS # When excluded it becomes current dir
            include
        FILES
            include/library_header.h
)

# target_link_libraries() links the libraries and describes the relation between targets
target_link_libraries(MyProgram
  PRIVATE
    MyLibrary
)

# properties required to build a target should be described with the PRIVATE scope keyword,
# those required to consume the target with INTERFACE, and properties needed for both are 
# described with PUBLIC.

# add_subdirectory() command allows us to incorporate CMLs located
# in subdirectories of the project.
add_subdirectory(SubdirectoryName)

### When you reconfigure use --clean-first with --build to avoid conflicts

include(foo.cmake) # used to include cmake command scripts
# cmake -P is called script mode which uses cmake as a command interpreter
set(name "value1;value2") # creates variable name with the given values(only str allowed)
message() # similar to print(f"") in python
macro() and function() # both create functions just in diff scope
if() else() endif() # there is no else if

# option() creates a cache variable with a default bool value
### to change the value of the cache variable use the -D flag like so
### "cmake --build build -DCACHE_VARIABLE"
### or by using set() in code
option(CACHE_VARIABLE "VALUE" ON)

CMAKE_CXX_STANDARD # sets the c++ standard the compiler needs to use

# CMake Presets come in two standard files, CMakePresets.json, which is intended
# to be a part of the project and tracked in source control; and CMakeUserPresets.json, 
# which is intended for local user configuration and should not be tracked in source control.
# To load presets use "cmake --build build --preset nameOfPreset"

# target_compile_features() command describes a minimum language standard as a target property.
target_compile_features(MyApp PRIVATE cxx_std_20)
target_compile_options(MyApp PRIVATE -Wall -Werror)

# The get_target_property() and set_target_properties() commands give direct access to a
# target's properties by name. They can even be used to attach arbitrary property names to a target.
add_library(Example)
set_target_properties(Example
  PROPERTIES
    Key Value
    Hello World
)

get_target_property(KeyVar Example Key)
get_target_property(HelloVar Example Hello)

message("Key: ${KeyVar}")
message("Hello: ${HelloVar}")

# The target_precompile_headers() command takes a list of header files, similar to target_sources(),
# and creates a precompiled header from them. This precompiled header is then force included
# into all translation units in the target.

# target_compile_features() describes a minimum language standard as a target property. 
target_compile_features(MyApp PRIVATE cxx_std_20)

# target_compile_definitions() describes compile definitions as target properties. It is the
# most common mechanism for communicating build configuration information to the source code itself.
target_compile_definitions(MyLibrary
  PRIVATE
    MYLIBRARY_USE_EXPERIMENTAL_IMPLEMENTATION

  PUBLIC
    MYLIBRARY_EXCLUDE_DEPRECATED_FUNCTIONS
)

### Used to provide specific control over the exact options being passed on the compile and link line.
target_compile_options(MyApp PRIVATE -Wall -Werror)
target_link_options(MyApp PRIVATE -T LinksScript.ld)

# Since compiler flags are specific to the compiler being used we can solve this issue by checking
# the CMAKE_<LANG>_COMPILER_FRONTEND_VARIANT where <LANG> is CXX

# CTest can be used to test the code. It is a task launcher which runs command and returns a numeric value.
# CMake provides direct integration with CTest via the enable_testing() and add_test() commands.
# These allow CMake to setup the necessary infrastructure in the build folder for CTest
# to discover, run, and report on various tests we might be interested in.
# After completing set up run
ctest --test-dir build # runs all available tests
ctest --test-dir build -R SpecificTest # runs specific tests

# the following is an example of a generator expression
target_compile_definitions(MyApp PRIVATE "MYAPP_BUILD_CONFIG=$<CONFIG>")

# --trace-source="filename" this flags gives every line run in the file that you give will be echoed to 
# the screen when it is run, letting you follow exactly what is happening

### DEBUGGING ###
# You can run CMake with CMAKE_BUILD_TYPE=Debug for full debugging, 
# RelWithDebInfo for a release build with some extra debug info.
# Release for an optimized release build, or MinSizeRel for a minimum size release
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug
gdb build-debug/simple_example


# cmake also provides various installation commands and various commands for finding
# & checking stuff and adding custom things