# When you want to read from a csv file and set it in a property in SOAP UI
`_import com.eviware.soapui.support.XmlHolder_`
`_def myTestCase = context.testCase_`
`_def counter,next,previous,size_`
`_File tickerEnumFile = new File("C:/AMS/Phone.txt") //make sure input.txt file already exists and contains different set of values sepearted by new line (CR)._`
`_List lines = tickerEnumFile.readLines()_`
`_size = lines.size.toInteger()_`
`_log.info size_`
`_propTestStep = myTestCase.getTestStepByName("JsonProperties") // get the Property TestSte_`
`_def x = Math.random()*(size-1) _`
`_log.info x_`
`_//i = String.valueOf(x).getAt(1)_`
`_i = x.toInteger()_`
`_tempValue = lines[i]_`
`_log.info i_`
`_def (value1,value2,value3)=tempValue.tokenize( ',' )_`
`_log.info "$value1 $value2 $value3 "_`
`_log.info "{sdffd3543:$value2}"_`
`_def JsonVal = /{"sdffd3543":"/+value2+/",/_`
`_JsonVal =JsonVal+ /"dfgdfg645":"/+value1+/",/_`
`_JsonVal = JsonVal+/"dfg43432vfs":"noise",/_`
`_JsonVal =JsonVal+ /"ftg45g":"/+value3+/"}/ _`
`_log.info "$JsonVal"_`
`_propTestStep.setPropertyValue("Value1", value1)//acct_`
`_propTestStep.setPropertyValue("Value2", value2)//prem_`
`_propTestStep.setPropertyValue("Value3", value3)//phone_`
`_propTestStep.setPropertyValue("JsonVal", JsonVal)//json value_`