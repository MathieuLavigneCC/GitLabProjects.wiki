TODO : fix first build :

```

> Task :instrumentCode FAILED
Gradle now uses separate output directories for each JVM language, but this build assumes a single directory for all classes from a source set. This behaviour has been deprecated and is scheduled to be removed in Gradle 5.0


FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':instrumentCode'.
> Forms instrumentation failed for /home/comptacom/Projets/GitLabProjects/src/main/java/com/ppolivka/gitlabprojects/comment/AddCommentDialog.form: : /home/comptacom/Projets/GitLabProjects/src/main/java/com/ppolivka/gitlabprojects/comment/AddCommentDialog.form: Class not found: javax.swing.JPanel

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 6m 56s
4 actionable tasks: 4 executed
```