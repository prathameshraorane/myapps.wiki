`/*`
 `* Note : You have to put an additional line at the end of the file. `
 `* `
 `* This program will check line by line & check if values in column two are matching, if yes then it will append the third line to the end of line`
 `* `
 `*/`

`import java.io.BufferedReader;`
`import java.io.FileReader;`
`import java.io.IOException;`
`import java.util.ArrayList;`
`import java.util.Arrays;`
`import java.util.Collections;`
`import java.util.List;`

`public class CombineValues `
`{`
	`private static final String FILENAME = "input.txt";`
	
	`public static void main(String[] args) `
	`{`
	
		`BufferedReader br = null;`
		`FileReader fr = null;`

		`try {`

			`fr = new FileReader(FILENAME);`
			`br = new BufferedReader(fr);`
			`int linenumber = 0 ;  `

			`String sCurrentLine;`
			
			`String previousline = "";`
			`String currentline = "";`

			`String previousbatch = "";`
			`String previoussr1 = "";`
			`String previoussr2 = "";`

			`String currentbatch = "";`
			`String currentsr1 = "";`
			`String currentsr2 = "";`
			
			`String finalstring = "";`
			
			`String[] currentstringarray; `

			`br = new BufferedReader(new FileReader(FILENAME));`

			`while ((sCurrentLine = br.readLine()) != null) `
			`{`
				`//System.out.println(sCurrentLine);`
				
				`currentstringarray = sCurrentLine.split("-");`
				
				`currentbatch =currentstringarray[0];`
				`//System.out.println(currentbatch);`
				
				`currentsr1 =currentstringarray[1];`
				`//System.out.println(currentsr1);`
				
				`currentsr2 =currentstringarray[2];`
				`//System.out.println(currentsr2);`
					
				`if(linenumber == 0)`
				`{`
					`//System.out.println("Inside i is zero");`
					`finalstring = currentbatch + "-" + currentsr1 + "-" + currentsr2 ;`
				`}`
				
				`if(linenumber != 0)`
				`{`
					`if(finalstring.equals(""))`
					`{`
						`//System.out.println("If final string is no value");`
						`//finalstring = currentbatch + "-" + currentsr1 + "-" + previoussr2 + "-" + currentsr2 ;`
						`finalstring = previousbatch + "-" + previoussr1 + "-" + previoussr2 ;`
						`//System.out.println("If final string is no value " + finalstring);`
					`}`

					`if(previousbatch.equals(currentbatch) && previoussr1.equals(currentsr1) )`
					`{`
						`finalstring = finalstring + "-" + currentsr2 ;`
						`//System.out.println("the final string " + finalstring );`
					`}`
					`else`
					`{`
						`//System.out.println("Inside else - line no. 81");`
						`finalstring = sortsomedata(finalstring);`
						`System.out.println(finalstring);`
						`finalstring = "";`
					`}`
				`}`
				
				`previousbatch = currentbatch ;`
				`previoussr1 = currentsr1;`
				`previoussr2 = currentsr2;`
				
				`linenumber++;`
				
				`//if(linenumber==10000)`
					`//break;`
			`}`

		`}`
		`catch (IOException e) `
		`{`
			`e.printStackTrace();`
		`} `
		`finally `
		`{`
			`try `
			`{`
				`if (br != null)`
					`br.close();`

				`if (fr != null)`
					`fr.close();`
			`}`
			`catch (IOException ex) `
			`{`
				`ex.printStackTrace();`
			`}`
		`}`
	`}`
	
	`public static String sortsomedata(String inputstring)`
	`{`
		`List<String> sortlinearray = new ArrayList<String>(Arrays.asList(inputstring.split("-")));`
		
		`String hdrid = "";`
		
		`hdrid = sortlinearray.get(0);`
		`sortlinearray.remove(0);`
		`Collections.sort(sortlinearray);`
		
		
		`inputstring = "";`
		
		`for (String s : sortlinearray)`
		`{`
			`inputstring += s + "-";`
		`}`

		`inputstring = inputstring.substring(0, inputstring.length() - 1);`
		`inputstring = hdrid + "-" + inputstring ;`
		
		`return inputstring;`
	`}`
	
	
`}`
