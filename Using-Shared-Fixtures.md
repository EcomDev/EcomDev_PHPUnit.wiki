Using of shared fixtures is improving performance of tests execution.

To use shared fixture for multiple tests in one test case class, use `@loadSharedFixture filename.yaml` annotation to test. If no filename is given then fixture with filename `default.yaml` will be used.