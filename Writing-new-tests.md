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
* 

# WebPluginTestCase
