# BaseTestCase
This test case provides some basic features to test the OWTF Framework, and it is a subclass of unittest.TestCase.
* If you define methods called **before** and **after**, they will be called before and after a test execution. It means that you could define a "before" method to set up some fixtures and then a "after" method, to clean up.
* To record the stdout with the method **init_stdout_recoding**. Once you have done this, you could get the stdout with **get_recorded_stdout(flush_buffer=False)** (optionally, you can flush the string buffer). When you have finished, you have to stop recording the stdout with **stop_stdout_recording**, to restore the real stdout object.
* To perform the stdout recording in two steps: first, call **init_stdout_recoding** and then, when you want to get the results and close the stream, call **get_recorded_stdout_and_close**.
* To get the absolute path from a relative path, use the **get_abs_path** method.
* To get the absolute path of a file located in the tests/test_cases/resources/ folder from a relative path, you could use the method **get_resource_path**.

# PluginTestCase
This test case is a subclass of the BaseTestCase described above. Is a test case used to test specifically the plugins of the OWTF framework and it runs a full featured OWTF instance during the test. You have to be careful with the changes performed to the instance during a test, because the same instance is **reused** in all the tests that belongs to the same test class for performance reasons.
* The method **owtf** accepts a string argument with the same syntax as the owtf.py script. To use this method, you have to provide the plugin group (with the -g option), the plugin type (with the -t option) and the plugin name (with the -o option). Example: `self.owtf("-g web -t active -o Application_Discovery")` This method will insert into the **owtf_output** instance variable the result returned by the plugin and stdout recorded during its execution. In addition, it will perform a "bug check", scanning this output looking for OWTF bug messages.
* The method **assert_external_tool_started(times)** makes sure that the number of tools started by the plugin is the same as expected.
* The method **assert_that_output_contains_lines(lines)** receives a list of strings, and makes sure that all the strings are in the **owtf_output** instance variable.
* The method **assert_that_output_contains(substring, times=None)** receives a string, and makes sure that it is contained in the **owtf_output** instance variable. If an integer _times_ argument is provided, it checks also the number of times that the string is contained in the results of the plugin.
* The method **assert_that_output_matches_more_than(regex, times)** checks that the output of the plugin matches with the regular expression provided, more than a specific number of times.
* The method **generate_random_token(length=15)** generates a random string (by default is 15 characters long). It is useful to make assertions with the content of the results.
* The method **get_resources** is a shortcut to the Core.Config.GetResources, and it is useful to get information about the resources used by the plugins.

# WebPluginTestCase
This test case is a subclass of PluginTestCase, so it mantains an instance of the OWTF in memory. In addition, this test case has been designed to test the Web plugins, so it offers some great features to achieve this goal, such as the quick setup of a web server for testing purposes.
* The methods **set_response(path, content="", headers={}, method="get", status_code=200)** and **set_response_from_file(path, file_path, headers={}, method="get", status_code=200)** allows the developer to specify the content of a web page, the headers that will be changed, the HTTP method that the server will respond to, and the status code that it has to return.
* There a also some dynamic methods, such as *set_get_response**, **set_post_response** or **set_post_response_from_file**. These methods are dynamically generated from set_response and set_response_from_file, and from a list of HTTP methods (head, get, post, put, delete, options, connect).
* The method **set_custom_handler(path, handler_class, init_params={})** allows the developer to specify a custom tornado.web.RequestHandler subclass to handle a specific path.
* The method **start_server** starts the sever, (a Tornado web server). The developer does not have to worry about stopping it, because it will be done automatically with the test clean up.
* Uncompleted: TODO