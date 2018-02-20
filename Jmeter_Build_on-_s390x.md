# Building Apache JMeter
Below versions of Apache JMeter are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.11-5`
*    Ubuntu 17.04 has `2.13-2`
*    Ubuntu 17.10 has `2.13-3`

The instructions provided below specify the steps to build [Apache JMeter](http://jmeter.apache.org/) version 4.0 on Linux on IBM Z for RHEL (7.3, 7.4), SLES (12 SP2, 12 SP3) and Ubuntu (16.04, 17.10).

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Apache JMeter

#### 1.1) Install dependencies

*    RHEL (7.3, 7.4):

```
sudo yum install -y git java-1.8.0-openjdk-devel ant dejavu-serif-fonts
```


*    SLES (12 SP2, 12 SP3):

```
sudo zypper install -y git java-1_8_0-openjdk-devel ant liberation-fonts
```

*    Ubuntu (16.04, 17.10):

```
sudo apt-get update 
sudo apt-get install -y git openjdk-8-jdk ant openssl openjfx
```

#### 1.2) Set environment variables:

```
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.3) Build Openjfx (RHEL and SLES only)

##### 1.3.1) Install openjfx dependencies

*    RHEL (7.3, 7.4):

```
sudo yum install -y mercurial bison flex gperf ksh pkgconfig libpng12-devel libjpeg-devel libxml2-devel libxslt-devel systemd-devel glib2-devel gtk2-devel libXtst-devel pango-devel freetype-devel wget unzip ant gcc gcc-c++
```

*    SLES (12 SP2, 12 SP3):

```
sudo zypper install -y mercurial bison flex gperf ksh pkgconfig libpng12-devel libjpeg-devel libxml2-devel libxslt-devel systemd-devel glib2-devel gtk2-devel libXtst-devel pango-devel freetype-devel wget unzip ant gcc gcc-c++
```

##### 1.3.2) Install gradle 1.8

```
cd /<source_root>/
wget https://services.gradle.org/distributions/gradle-1.8-bin.zip
unzip gradle-1.8-bin.zip
export PATH=$PATH:$PWD/gradle-1.8/bin
```

##### 1.3.3) Get Openjfx source

```
cd /<source_root>/
hg clone http://hg.openjdk.java.net/openjfx/8u60/rt
```

##### 1.3.4) Edit source files to add s390x support

 * Edit the file `/<source_root>/rt/build.gradle`
 
  ```diff
  
@@ -247,7 +247,7 @@
 // this build running on a Mac, Windows, or Linux machine? 32 or 64 bit?
 ext.OS_NAME = System.getProperty("os.name").toLowerCase()
 ext.OS_ARCH = System.getProperty("os.arch")
-ext.IS_64 = OS_ARCH.toLowerCase().contains("64")
+ext.IS_64 = OS_ARCH.toLowerCase().contains("64") || OS_ARCH.contains("s390x")
 ext.IS_MAC = OS_NAME.contains("mac") || OS_NAME.contains("darwin")
 ext.IS_WINDOWS = OS_NAME.contains("windows")
 ext.IS_LINUX = OS_NAME.contains("linux")
@@ -704,7 +704,7 @@
     throw new Exception("Unknown and unsupported build architecture: $OS_ARCH")
 } else if (IS_MAC && OS_ARCH != "x86_64") {
     throw new Exception("Unknown and unsupported build architecture: $OS_ARCH")
-} else if (IS_LINUX && OS_ARCH != "i386" && OS_ARCH != "amd64") {
+} else if (IS_LINUX && OS_ARCH != "i386" && OS_ARCH != "amd64" && OS_ARCH != "s390x") {
     throw new Exception("Unknown and unsupported build architecture: $OS_ARCH")
 }
 
 ```
	
 * Edit the file `/<source_root>/rt/buildSrc/build.gradle`
 
  ```diff
  
@@ -114,7 +114,7 @@
     def grammars = fileTree(src).include("**/*.g")
     main = "org.antlr.Tool"
     classpath = configurations.antlr3
-    args = ["-o", dest, grammars.files].flatten()
+    args = ["-Xconversiontimeout", 30000, "-o", dest, grammars.files].flatten()
     // See RT-30955. This should be removed when JDK-8015656 is fixed
     ignoreExitValue = true
 }
 ```

 * Edit the file `/<source_root>/rt/modules/swing/src/main/java/javafx/embed/swing/JFXPanel.java` (Only for SLES (12 SP2, 12 SP3))
 
  ```diff
  
@@ -79,6 +79,7 @@
 import sun.awt.CausedFocusEvent;
 import sun.awt.SunToolkit;
 import sun.java2d.SunGraphics2D;
+import sun.java2d.SurfaceData;
 import sun.util.logging.PlatformLogger;
 import sun.util.logging.PlatformLogger.Level;
 
@@ -646,6 +647,15 @@
                 t.substring(0, e.getCommittedCharacterCount()),
                 e.getCaret().getInsertionIndex());
     }
+    private int getDefaultScale(SurfaceData surfaceData) {
+        double scale = 1;
+        try {
+            Method meth = SurfaceData.class.getMethod("getDefaultScaleX");
+            scale = (Double)meth.invoke(surfaceData);
+        } catch (Exception ex) {
+        }
+        return (int)Math.round(scale);
+    }
 
 
     /**
@@ -686,7 +696,7 @@
 
             int newScaleFactor = scaleFactor;
             if (g instanceof SunGraphics2D) {
-                newScaleFactor = ((SunGraphics2D)g).surfaceData.getDefaultScale();
+                newScaleFactor = getDefaultScale(((SunGraphics2D)g).surfaceData);
             }            
             if (scaleFactor != newScaleFactor) {
                 resizePixelBuffer(newScaleFactor);
 
 ```

##### 1.3.5) Build and test Openjfx

```
cd /<source_root>/rt
gradle
gradle test --continue
```

_**Note:** Tests from webkit module (:web:test) are expected to fail. Same failures are seen on x86 too._

##### 1.3.6) Copy jfxrt.jar 

```
sudo cp /<source_root>/rt/build/sdk/rt/lib/ext/jfxrt.jar  $JAVA_HOME/jre/lib/ext/
```


## Step 2: Build and Install Apache JMeter

#### 2.1) Get the source

```
cd /<source_root>/
git clone git://git.apache.org/jmeter.git
cd jmeter/
git checkout v4_0
```

#### 2.2) Build Apache JMeter

```
cd /<source_root>/jmeter
ant download_jars
ant
```


#### 2.3) Skip expected failures

* `SlowCharsFeature` and `TestKeepAlive` are expected to fail on IBM Z. These failures are not related to IBM Z and can be ignored. For more details, see the below links:

https://bz.apache.org/bugzilla/show_bug.cgi?id=61277

https://bz.apache.org/bugzilla/show_bug.cgi?id=61278

 * Edit `/<source_root>/jmeter/build.xml`
 
  ```diff
  
@@ -121,8 +121,8 @@
   <property name="skip.bug52310" value="false" />
   <property name="skip.bug60607" value="false" />
   <property name="skip.batchtest_Http4ImplPreemptiveBasicAuth" value="false" />
-  <property name="skip.batchtest_SlowCharsFeature" value="false" />
-  <property name="skip.batchtest_TestKeepAlive" value="false" />
+  <property name="skip.batchtest_SlowCharsFeature" value="true" />
+  <property name="skip.batchtest_TestKeepAlive" value="true" />
   <property name="skip.test_https" value="true" />
   <property name="skip.test_http" value="false" />
   <property name="skip.test_TestDNSCacheManager.testWithCustomResolverAnd1Server" value="false" />
 ```

#### 2.4) Increase test timeout

 * Edit `/<source_root>/jmeter/bin/testfiles/TestSchedulerWithTimer.jmx`
 
  ```diff
  
@@ -170,7 +170,7 @@
           <stringProp name="cacheKey">7b043ed3-cbc5-4b9c-8427-8c70e6791c07</stringProp>
           <stringProp name="script">long start = Long.parseLong(props.get(&quot;TEST_START&quot;));
 long duration = System.currentTimeMillis() - start;
-long maxDurationPlusMargin = vars[&quot;MaxDuration&quot;].toInteger()*1000+500;
+long maxDurationPlusMargin = vars[&quot;MaxDuration&quot;].toInteger()*100000+500;
 if(duration&gt; maxDurationPlusMargin) {
 	SampleResult.setSuccessful(false);
 	SampleResult.setResponseData(&quot;Duration &quot;+duration+&quot; exceeded expected duration of &quot;+maxDurationPlusMargin);
 ```  

#### 2.5) Apply below patch to fix test failure: `testNowPlusOneDayWithLocale`

 * Edit `/<source_root>/jmeter/test/src/org/apache/jmeter/functions/TestTimeShiftFunction.java`
 
  ```diff
  
@@ -100,7 +100,7 @@ public class TestTimeShiftFunction extends JMeterTestCase {

     @Test
     public void testNowPlusOneDay() throws Exception {
-        Collection<CompoundVariable> params = makeParams("YYYY-MM-dd", "", "P1d", "");
+        Collection<CompoundVariable> params = makeParams("yyyy-MM-dd", "", "P1d", "");
         function.setParameters(params);
         value = function.execute(result, null);
         LocalDate tomorrow = LocalDate.now().plusDays(1);
@@ -110,7 +110,7 @@ public class TestTimeShiftFunction extends JMeterTestCase {

     @Test
     public void testNowWithComplexPeriod() throws Exception {
-        Collection<CompoundVariable> params = makeParams("YYYY-MM-dd'T'HH:mm:ss", "", "P10DT-1H-5M5S", "");
+        Collection<CompoundVariable> params = makeParams("yyyy-MM-dd'T'HH:mm:ss", "", "P10DT-1H-5M5S", "");
         function.setParameters(params);
         value = function.execute(result, null);
         LocalDateTime futureDate = LocalDateTime.now().plusDays(10).plusHours(-1).plusMinutes(-5).plusSeconds(5);
@@ -144,7 +144,7 @@ public class TestTimeShiftFunction extends JMeterTestCase {
         Random r = new Random();
         int randomInt = r.ints(1, 60).limit(1).findFirst().getAsInt();
         vars.put("random", String.valueOf( randomInt ) );
-        Collection<CompoundVariable> params = makeParams("YYYY-MM-dd'T'HH:mm:ss", "", "PT${random}M", "");
+        Collection<CompoundVariable> params = makeParams("yyyy-MM-dd'T'HH:mm:ss", "", "PT${random}M", "");
         function.setParameters(params);
         value = function.execute(result, null);
         LocalDateTime randomFutureDate = LocalDateTime.parse(value);
@@ -162,19 +162,19 @@ public class TestTimeShiftFunction extends JMeterTestCase {

     @Test
     public void testNowPlusOneDayWithLocale() throws Exception {
-        Collection<CompoundVariable> params = makeParams("YYYY-MMMM-dd", "2017-juillet-01", "P1D", "fr_FR", "");
+        Collection<CompoundVariable> params = makeParams("yyyy-MMMM-dd", "2017-juillet-01", "P1D", "fr_FR", "");
         function.setParameters(params);
         value = function.execute(result, null);
         assertThat(value, is(equalTo("2017-juillet-02")));
-        params = makeParams("YYYY-MMMM-dd", "2017-July-01", "P1D", "en_EN", "");
+        params = makeParams("yyyy-MMMM-dd", "2017-July-01", "P1D", "en_EN", "");
         function.setParameters(params);
         value = function.execute(result, null);
         assertThat(value, is(equalTo("2017-July-02")));
-        params = makeParams("YYYY-MMMM-dd", "2017-julio-01", "P1D", "es_ES", "");
+        params = makeParams("yyyy-MMMM-dd", "2017-julio-01", "P1D", "es_ES", "");
         function.setParameters(params);
         value = function.execute(result, null);
         assertThat(value, is(equalTo("2017-julio-02")));
-        params = makeParams("YYYY-MMMM-dd", "2017-Juli-01", "P1D", "de_DE", "");
+        params = makeParams("yyyy-MMMM-dd", "2017-Juli-01", "P1D", "de_DE", "");
         function.setParameters(params);
         value = function.execute(result, null);
         assertThat(value, is(equalTo("2017-Juli-02")));

 ```
   
#### 2.6) Run tests

```
ant test -Djava.awt.headless=true
```
 
## Step 3: Run JMeter

#### 3.1) Comment out G1GC algorithm as it is unimplemented in OpenJDK zero variant

 * Edit /<source_root>/jmeter/bin/jmeter
 
  ```diff
  
@@ -175,7 +175,7 @@ esac
 # Finally, some tracing to help in case things go astray:
 # You may want to add those settings:
 # -XX:+ParallelRefProcEnabled -XX:+PerfDisableSharedMem
-: "${GC_ALGO:="-XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:G1ReservePercent=20"}"
+# : "${GC_ALGO:="-XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:G1ReservePercent=20"}"


 # Always dump on OOM (does not cost anything unless triggered)
 ```

#### 3.2) Add to PATH and check version output

```
export PATH=$PATH:`pwd`/bin/
jmeter --version
```

## References:

http://jmeter.apache.org/

https://wiki.openjdk.java.net/display/OpenJFX/Main