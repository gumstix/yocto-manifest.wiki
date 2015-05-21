This article assumes you have the [Gumstix Yocto SDK](https://github.com/gumstix/yocto-manifest/wiki/Cross-Compile-with-Yocto-SDK) already installed on your workstation. If you simply would like to run a Java program, you can complete up to the "[Setting up the environment section](https://github.com/gumstix/yocto-manifest/wiki/Cross-Compile-with-Yocto-SDK#setting-up-the-environment)". 

As of Yocto 1.7, the Yocto SDK does not support Java as extensively as C/C++. There are no Yocto Eclipse plugins for Java projects. Also neither a java compiler (`javac`) nor useful Java environment variables are packaged in the SDK. 

The SDK is still useful as we can compile code against the sysroot that matches the actual hardware. In this article you will compile and deploy a simple `TwoWaySerialComm` Java app that dumps the standard output into a unoccupied serial console and vice versa. It is [originally written](http://eclipsesource.com/blogs/2012/10/17/serial-communication-in-java-with-raspberry-pi-and-rxtx/) by Johannes Eickhold for [EclipseSource.com](http://eclipsesource.com). 

This program relies on [RXTX](http://rxtx.qbang.org/), a Java communication API. RXTX is available as a [recipe](http://layers.openembedded.org/layerindex/recipe/4223/) and is also a part of the Gumstix Yocto SDK like below:

```
/sdk/1.7.1/sysroots/cortexa8hf-vfp-neon-poky-linux-gnueabi$ find ./ -name *.jar
./usr/share/java/rxtx.jar
./usr/share/java/RXTXcomm.jar
```

### Prepare your COM for Java
Here we install JRE, JVM, and misc on your Gumstix COM:

```
$ smart update
$ smart install cacao classpath classpath-common \
classpath-tools librxtx-java openjdk-7-jre
```

### Compile Java

Copy the following source code into `TwoWaySerialComm.java` file:

```
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

import gnu.io.CommPort;
import gnu.io.CommPortIdentifier;
import gnu.io.SerialPort;
 
public class TwoWaySerialComm {
 
  void connect( String portName ) throws Exception {
    CommPortIdentifier portIdentifier = CommPortIdentifier.getPortIdentifier( portName );
    if( portIdentifier.isCurrentlyOwned() ) {
      System.out.println( "Error: Port is currently in use" );
    } else {
      int timeout = 2000;
      CommPort commPort = portIdentifier.open( this.getClass().getName(), timeout );
 
      if( commPort instanceof SerialPort ) {
        SerialPort serialPort = ( SerialPort )commPort;
        serialPort.setSerialPortParams( 57600,
                                        SerialPort.DATABITS_8,
                                        SerialPort.STOPBITS_1,
                                        SerialPort.PARITY_NONE );
 
        InputStream in = serialPort.getInputStream();
        OutputStream out = serialPort.getOutputStream();
 
        ( new Thread( new SerialReader( in ) ) ).start();
        ( new Thread( new SerialWriter( out ) ) ).start();
 
      } else {
        System.out.println( "Error: Only serial ports are handled by this example." );
      }
    }
  }
 
  public static class SerialReader implements Runnable {
 
    InputStream in;
 
    public SerialReader( InputStream in ) {
      this.in = in;
    }
 
    public void run() {
      byte[] buffer = new byte[ 1024 ];
      int len = -1;
      try {
        while( ( len = this.in.read( buffer ) ) > -1 ) {
          System.out.print( new String( buffer, 0, len ) );
        }
      } catch( IOException e ) {
        e.printStackTrace();
      }
    }
  }
 
  public static class SerialWriter implements Runnable {
 
    OutputStream out;
 
    public SerialWriter( OutputStream out ) {
      this.out = out;
    }
 
    public void run() {
      try {
        int c = 0;
        while( ( c = System.in.read() ) > -1 ) {
          this.out.write( c );
        }
      } catch( IOException e ) {
        e.printStackTrace();
      }
    }
  }
 
  public static void main( String[] args ) {
    String SerialPortID = args[0];
    System.setProperty("gnu.io.rxtx.SerialPorts", SerialPortID);
    try {
      ( new TwoWaySerialComm() ).connect( args[0] );
    } catch( Exception e ) {
      System.out.println( "Can't find serial port\n" );
      e.printStackTrace();
    }
  }
}
```

Note that the code has been slightly modified from the [original version](http://eclipsesource.com/blogs/2012/10/17/serial-communication-in-java-with-raspberry-pi-and-rxtx/). The original code is missing some key `import` clause. It also fails to set the default port for RXTX.

Before we compile, let's set `classpath`:
```
export CLASSPATH="/sdk/1.7.1/sysroots/cortexa8hf-vfp-neon-poky-linux-gnueabi\
/usr/share/java/RXTXcomm.jar"
```
Skipping this step will result in compile error.

Then you can compile like below:

```
javac TwoWaySerialComm.java
```

Here, you are using javac provided by your host machine. This is one of the shortcomings of current Yocto SDK. Yocto 1.7 does not package the compiler into the SDK.

###Deploy
If the code compiled, you should have 4 files:
```
$ ls TwoWaySerialComm*
TwoWaySerialComm.class  TwoWaySerialComm.java
TwoWaySerialComm$SerialReader.class  TwoWaySerialComm$SerialWriter.class
```

Now you can copy the executables to your Gumstix COM:

```
scp *.class root@overo.local:/home/root/
```

###
On your COM, set up these environment variables for shared objects and for user classes:

```
export LD_LIBRARY_PATH="/usr/lib/jni"
export CLASSPATH="/usr/share/java/RXTXcomm.jar:/home/root/"
```

### Run
The example program will refer to locations above when it executes:

```
java TwoWaySerialComm /dev/ttyO0
```