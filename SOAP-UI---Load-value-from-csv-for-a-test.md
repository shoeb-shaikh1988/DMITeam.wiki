When you want to read from a csv file and set it in a property in SOAP UI
`import com.eviware.soapui.support.XmlHolder`
`def myTestCase = context.testCase`
`def counter,next,previous,size`
`File tickerEnumFile = new File("C:/AMS/Phone.txt") //make sure input.txt file already exists and contains different set of values sepearted by new line (CR).`
`List lines = tickerEnumFile.readLines()`
`size = lines.size.toInteger()`
`log.info size`
`propTestStep = myTestCase.getTestStepByName("JsonProperties") // get the Property TestSte`
`def x = Math.random()*(size-1) `
`log.info x`
`//i = String.valueOf(x).getAt(1)`
`i = x.toInteger()`
`tempValue = lines[i]`
`log.info i`
`def (value1,value2,value3)=tempValue.tokenize( ',' )`
`log.info "$value1 $value2 $value3 "`
`log.info "{sdffd3543:$value2}"`
`def JsonVal = /{"sdffd3543":"/+value2+/",/`
`JsonVal =JsonVal+ /"dfgdfg645":"/+value1+/",/`
`JsonVal = JsonVal+/"dfg43432vfs":"noise",/`
`JsonVal =JsonVal+ /"ftg45g":"/+value3+/"}/ `
`log.info "$JsonVal"`
`propTestStep.setPropertyValue("Value1", value1)//acct`
`propTestStep.setPropertyValue("Value2", value2)//prem`
`propTestStep.setPropertyValue("Value3", value3)//phone`
`propTestStep.setPropertyValue("JsonVal", JsonVal)//json value```