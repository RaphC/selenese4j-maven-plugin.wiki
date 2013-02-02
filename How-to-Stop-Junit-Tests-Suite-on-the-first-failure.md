# Introduction
The default Junit framework behavior is to perform the whole tests execution whatever their status. But sometimes you want or you need to stop the execution if one of the test fails particularly if they depends each other.

# Integration Tests : Chaining contextual tests case
In the context of integration tests where we want to check a complex flow, a test case can represents a step which has to be successfully runned before executing the next test. 

# Modifying Junit behavior
We're using three Junit components in order to stop JUnit on the first failure :

* RunListener : listen any failure event
* RunNotifier : triggers the junit execution stop by the _pleaseStop()_ method invocation.

    	/**
    	* 
    	*/
    	package com.github.it.test.runner.notification;
    	
    	import org.junit.runner.notification.Failure;
    	import org.junit.runner.notification.RunListener;
    	import org.junit.runner.notification.RunNotifier;
    	
    	/**
    	* @author Raphael
    	*
    	*/
    	public class FailFastListener extends RunListener {
        
        private RunNotifier runNotifier;
        
        /**
        * Allow this Listener to access runNotifier
        */
        public FailFastListener(RunNotifier runNotifier) {
                super();
                this.runNotifier=runNotifier;
        }
        
        /*
         * (non-Javadoc)
         * @see org.junit.runner.notification.RunListener#testFailure(org.junit.runner.notification.Failure)
         */
        @Override
        public void testFailure(Failure failure) throws Exception {
                this.runNotifier.pleaseStop();
        }
    	}



* Customized Suite component : Customized JUnit runner used by the framework to process execution. 

    	/**
    	* 
    	*/
    	package com.github.it.test.runners;
    	
    	import org.junit.runner.notification.RunNotifier;
    	import org.junit.runners.Suite;
    	import org.junit.runners.Suite.SuiteClasses;
    	import org.junit.runners.model.InitializationError;
    	
    	import com.github.it.test.runner.notification.FailFastListener;
    	
    	/**
    	* @author Raphael
    	*
    	*/
    	public class StopOnFirstFailureSuite extends Suite {
    	
        /**
         * 
         * @param klass
         * @param suiteClasses
         * @throws InitializationError
         */
        public StopOnFirstFailureSuite(Class<?> klass, Class<?>[] suiteClasses) throws InitializationError {
                super(klass, suiteClasses);
        }

        public StopOnFirstFailureSuite(Class<?> klass) throws InitializationError {
                super(klass, klass.getAnnotation(SuiteClasses.class).value());
        }

        
        /*
         * (non-Javadoc)
         * @see org.junit.runners.ParentRunner#run(org.junit.runner.notification.RunNotifier)
         */
        @Override
        public void run(RunNotifier runNotifier) {
                runNotifier.addListener(new FailFastListener(runNotifier));
                super.run(runNotifier);
        }
    	}

* SuiteClasses : Our suite class from which manages tests case execution flow 

    	/**
    	* 
    	*/
    	package com.github.it;
    	
    	import org.junit.runner.RunWith;
    	import org.junit.runners.Suite.SuiteClasses;
    	
    	import com.github.it.test.runners.StopOnFirstFailureSuite;
    	
    	/**
    	* @author Raphael
    	*
    	*/
    	@RunWith(StopOnFirstFailureSuite.class)
    	@SuiteClasses({
    	com.github.it.Simple1TestCase.class,
    	com.github.it.Simple2TestCase.class,
    	})
    	public class SimpleTestSuite {
    	
    	
    	}