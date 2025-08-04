# Intro-to-log-analysis
This is the final room in the “log analysis” section of SOC Level Two. We previously covered the basics of logs, including logging fundamentals, data sources, collection methods, and analysis principles. We skipped over the Log Operation, as it was only theory and TryHackMe provides comprehensive explanations. In this room, we’ll dive into log analysis methodologies, best practices, and vital tools for efficient detection and response across different domains.

Task 2 — Log Analysis Basics

This task involves a brief review of fundamental log concepts and provides additional information. There are no questions to answer in this task, so please read through it, and I’ll see you in the next task.

Task 3 — Investigation Theory

This task is theory-heavy and focuses on essential log analysis fundamentals, which include creating timelines, ensuring timestamp consistency, understanding super timelines, using data visualisation, implementing log monitoring, and leveraging threat intelligence for more efficient log analysis.

1. What’s the term for a consolidated chronological view of logged events from diverse sources, often used in log analysis and digital forensics?

Based on the notes, a super timeline is a consolidated view of data from multiple log sources, which is instrumental in comprehensively understanding complex security incidents.

2. Which threat intelligence indicator would 5b31f93c09ad1d065c0491b764d04933 and 763f8bdbc98d105a8e82f36157e98bbe be classified as?

If you have done the SOC level one or any other blue team rooms on THM, You will recognise these as File Hashes. These alphanumeric strings typically represent unique identifiers for specific files and are used to detect potentially malicious or altered files in log analysis and security monitoring.

Task 4 — Detection Engineering

This task goes into log data analysis theory, focusing on recognizing patterns and trends to improve threat detection and incident response. It covers abnormal user behaviour and common attack signatures like SQL injection, XSS, and path traversal. Through detailed examples and insights, the task aids in understanding these concepts, setting the stage for practical application, which I promise is coming soon.

1. What is the default file path to view logs regarding HTTP requests on an Nginx server?

The default file path to view logs regarding HTTP requests on an Nginx server is:

/var/log/nginx/access.log

2. A log entry containing %2E%2E%2F%2E%2E%2Fproc%2Fself%2Fenviron was identified. What kind of attack might this infer?

The log entry “%2E%2E%2F%2E%2E%2Fproc%2Fself%2Fenviron” indicates a Path Traversal or Directory Traversal attack. In this attack, the attacker attempts to access files or directories outside the intended directory structure by using sequences like “../” to navigate to directories they shouldn’t have access to. In the provided log entry, “%2E” represents URL encoding for a period (.), and “%2F” represents a forward slash (/). This indicates an attempt to navigate upwards in the file system hierarchy, which is a common technique used in path traversal attacks to access sensitive files or directories.

Task 5 — Automated vs. Manual Analysis

This is the final theory task for now, and it discusses the advantages and disadvantages of automated analysis versus manual analysis in log analysis, providing a straightforward comparison of these two approaches.

1. A log file is processed by a tool which returns an output. What form of analysis is this?

The analysis where a log file is processed by a tool, which then generates an output, is known as Automated Log Analysis.

2. An analyst opens a log file and searches for events. What form of analysis is this?

As you have probably already answered, this is the opposite of automated log analysis — it’s manual log analysis.

Task 6 Log Analysis Tools: Command Line

We’ve now arrived at the practical part of this room. To keep things straightforward, I recommend downloading Oracle VM VirtualBox and setting up a Linux virtual machine.I’m using the Kali 2021. While it’s possible to analyse the provided logs on a different operating system, this room is focused on Linux, and the commands you’ll learn primarily use Bash, the default shell for most Linux systems.

For this write-up, I’ll also use Linux for the activities in this room. If there’s a request, I can create a second post where I perform the same tasks in Windows.

Once you’ve set everything up, download the logs, open them in the terminal, follow the notes, and practise the commands explained in the task. After completing the practical exercises, we’ll move on to the questions.

1. Use a combination of the above commands on the apache.log file to return only the URLs. What is the flag that is returned in one of the unique entries?

In practice, using Linux commands for log analysis can be highly effective, especially when combining various commands. Relying solely on the “cat” command would be time-consuming when dealing with a large number of logs. In real-world scenarios, time is crucial, particularly when defending against potential attacks.

The question at hand involves searching for a flag unique to one of the URLs, which means we need to focus on a specific field within the logs. To achieve this, we will utilise the “cut” command. However, it’s important to note that we can’t simply use “cut + URL” right away. We need to identify the field number where the URL is located within our logs. To do this, we will start by using the “cat” command to read a random log and separate each field. Then, we’ll count these fields to determine the field number containing the URL.

Zoom image will be displayed

To locate the URL field, we counted and found it to be the 7th field in the log. The command:

cut -d ‘ ’ -f7 apache.log
<img width="627" height="227" alt="image" src="https://github.com/user-attachments/assets/ba4c2ccc-25fa-46d5-a149-cc597fb6191f" />


will provide the result we need by displaying the entire list of URLs. However, if we notice duplicate URLs in the list, we can make our search more concise with the following commands:

cut -d ‘ ’ -f7 apache.log | sort | uniq
<img width="433" height="140" alt="image" src="https://github.com/user-attachments/assets/437858b8-b4fd-4e80-833d-eefa310b6589" />


This will remove duplicates and give us the flag. As mentioned in the notes, “sort” and “uniq” are often used together to enhance the efficiency of searches, and they both have additional flags for customization.

2. In the apache.log file, how many total HTTP 200 responses were logged?

The question seeks the total count of “HTTP 200” responses. To accomplish this, we’ll utilise the “grep” command, which is handy for locating log entries that match specific criteria. When combined with the “-c” flag, it will count the number of results. So, for the question, we will use the following command to grep for “200” and determine the count:

grep -c “200” apache.log
<img width="291" height="63" alt="image" src="https://github.com/user-attachments/assets/2f78de96-2312-45c7-b878-1214b1dee3a1" />


3. In the apache.log file, which IP address generated the most traffic?

This task involves a more complex analysis, requiring the application of several concepts learned in the previous sections. We need to extract IP addresses and create a list based on their frequency of occurrence. Let’s break it down step by step.

First, we will use the “cut” command to extract the IP addresses. As we learned earlier, the IP address field is 1. To do this, we can use the following command:

cut -d ‘ ’ -f1 apache.log
<img width="262" height="165" alt="image" src="https://github.com/user-attachments/assets/f0075d2e-1b49-4678-b1f3-889be7c1b0b1" />


Indeed, we now have a lengthy list of extracted IP addresses, but it won’t be very helpful unless we want to manually tally them. Similar to the first question, we can make use of the “sort -n” (this will sort in numerical order) and “uniq” commands to eliminate duplicates and create a more manageable list:

cut -d ‘ ’ -f1 apache.log | sort -n | uniq
<img width="489" height="164" alt="image" src="https://github.com/user-attachments/assets/baf13d59-0551-4503-8992-f7ab741c3dbe" />


We have successfully removed duplicates and sorted the IP addresses numerically. However, we still need to identify which of these IPs generated the most traffic. To achieve this, we can add the “-c” flag to the “uniq” command:

cut -d ‘ ’ -f1 apache.log | sort -n | uniq -c
<img width="396" height="164" alt="image" src="https://github.com/user-attachments/assets/85d6e29c-d466-4b1c-897a-8ce4f35a1c3e" />


With the addition of the “-c” flag, we now have a count of how many times each IP address appears, making it possible to identify the IP generating the most traffic. To find the IP with the highest count, we can either manually scroll and look for the highest number or use the “sort” command to arrange the list for us. Let’s go ahead and use the following command:

cut -d ‘ ’ -f1 apache.log | sort -n | uniq -c | sort -n -r
<img width="492" height="134" alt="image" src="https://github.com/user-attachments/assets/c70dddbc-25bc-4a57-adf8-a3a06a225f4e" />

This command will sort the list in descending order, placing the IP address with the highest count at the top.


Indeed, with the command provided, the IP address generating the most traffic is conveniently displayed at the top of the list, saving us the effort of manual scrolling and searching.

Get Luigi Venditto’s stories in your inbox
Join Medium for free to get updates from this writer.

Enter your email
Subscribe
4.What is the complete timestamp of the entry where 110.122.65.76 accessed /login.php?

This question may seem complex, but it involves searching for entries that meet two specific criteria. To achieve this, we can use the “grep” command. By grepping only the IP addresses in this small log, we can find the answer by examining the results.
<img width="720" height="213" alt="image" src="https://github.com/user-attachments/assets/7b9a42c5-d4eb-4afd-b795-c04a78f50dee" />

Zoom image will be displayed

In a real-world scenario with a larger volume of logs, it’s more efficient to use a command like:

grep “110.122.65.76” apache.log | grep “/login.php”

This command searches the “apache.log” for the specified IP address and then narrows the search further by looking for the URL “/login.php”. This approach provides a more precise and targeted result, which is especially valuable when dealing with extensive log data.
<img width="720" height="71" alt="image" src="https://github.com/user-attachments/assets/c1a8c58a-89a8-426d-8250-ac4e7adaa7b4" />

Zoom image will be displayed

Task 7 Log Analysis Tools: Regular Expressions

This task introduces the use of regular expressions (regex) in log analysis. Regex is used for searching, matching, and manipulating text data, which is valuable in log analysis. The room covers basic regex usage with the “grep” command, demonstrating how to extract relevant information from log entries and use regex for log parsing. It emphasises the importance of regex in log analysis for structured data extraction and log manageability.

Now, let’s move on to the questions.

1. How would you modify the original grep pattern above to match blog posts with an ID between 22–26?

This is straightforward; we simply follow the example in the notes and change the ID numbers:

grep -E ‘post=2[2–6]’ apache-ex2.log
<img width="720" height="132" alt="image" src="https://github.com/user-attachments/assets/73f9d740-c4a6-45e2-8951-60ccb8f2e373" />

Zoom image will be displayed

As we can see it matches the desired range of blog post IDs in the log file.

2. What is the name of the filter plugin used in Logstash to parse unstructured log data?

Once more, as mentioned in the notes, it is the Grok plugin that is used to parse unstructured log data.

Task 8 Log Analysis Tools: CyberChef

CyberChef, created by GCHQ, is an essential tool for performing various operations in these types of tasks, earning it the nickname “Cyber Swiss Army Knife” because of its wide range of functions. It will prove to be a highly valuable tool in your cybersecurity and log analysis endeavours.

In this task, you’ll delve into the practical application of regular expressions (regex) using CyberChef, a versatile data manipulation tool. It’s all about learning how to effectively utilise regex to search and match data, particularly in log files. The provided example demonstrates how to extract IP addresses from SSH authentication attempts using regex patterns. Additionally, you’ll discover how to upload files and folders into CyberChef, making it an essential resource for log analysis and data processing.

For this task you can download the file directly to your machine, and you won’t need a VM. CyberChef is accessible from your browser, and after reviewing the notes and understanding how it works, you can download the file and upload it to CyberChef, just like the example provided.
<img width="697" height="315" alt="image" src="https://github.com/user-attachments/assets/2b814889-db5e-49ab-81a3-e3830281c3e4" />


1. Upload the log file named “access.log” to CyberChef. Use regex to list all of the IP addresses. What is the full IP address beginning in 212?

In the recipe column, let’s add the Regular Expression operation by searching for it in the operations list. Once you find it, you can use the built-in regex for IPv4 addresses. In the output format, choose “List matches” so that you have an easy-to-read list of matched IP addresses. This will help you extract and view the IP addresses from the provided data more conveniently.
<img width="422" height="480" alt="image" src="https://github.com/user-attachments/assets/261c0ebf-1fbb-419f-a8bf-a0c2e3577858" />


Once you have the list of matched IP addresses in CyberChef, you can either scroll through the list until you find the IP address or use the trusty Ctrl + F to search for “212” within the list. This will help you quickly locate and confirm the desired IP address as your answer.


2. Using the same log file from Question #2, a request was made that is encoded in base64. What is the decoded value?

This question has a little more complexity to it but with our trusty tool CyberChef this will not be a problem as long as we tackle it logically. To find the encoded request, you can use CyberChef’s regular expression operation. This time, instead of using the built-in regex for IP addresses, you’ll create a custom regex pattern to match requests typically made with the POST or GET methods. Here’s the pattern to use:

(POST | GET) /.*=

Make sure to set the “Output format” to “List matches,” and this should provide you with the results you need. This pattern will help you identify and extract the encoded request from the data.
<img width="720" height="397" alt="image" src="https://github.com/user-attachments/assets/61f2a679-998c-40d9-988b-dc1874033ef8" />

Zoom image will be displayed

We now have four results, but we can identify that the third result is suspicious because it consists of entirely random alphanumeric characters and ends with “==” — a common indicator of Base64 encoding.


So, let’s see if it’s true. Open a new recipe, copy and paste that string into a new input, then search for the “From Base64” operation and add it to the recipe. The default settings should be fine.

Zoom image will be displayed
<img width="720" height="180" alt="image" src="https://github.com/user-attachments/assets/a0c0161f-3b30-4c5f-89ca-5493e59dc975" />


It appears we were correct, and there’s our flag!

4.Using CyberChef, decode the file named “encodedflag.txt” and use regex to extract by MAC address. What is the extracted value?

Now let’s upload the “encodedflag.txt” into CyberChef.
<img width="680" height="293" alt="image" src="https://github.com/user-attachments/assets/062ef260-74df-4c7e-b605-95c7ee1fd352" />


We can see that this file appears to be encoded in Base64. Before we use regex to extract the MAC address, we’ll need to decode it by adding the “From Base64” operation.
<img width="407" height="167" alt="image" src="https://github.com/user-attachments/assets/3d96a262-5531-4460-a4d1-0fb0603c995f" />


After that, add the “Regular expression” operation and use the default built-in MAC address regexes.
<img width="400" height="426" alt="image" src="https://github.com/user-attachments/assets/81bbaf0f-d353-4c5b-a908-2128278b3b5d" />


This will give us the output that we need.
<img width="400" height="179" alt="image" src="https://github.com/user-attachments/assets/1dedc380-0017-4422-8365-d78ce18663e0" />


Task 9 Log Analysis Tools: Yara and Sigma

We’re nearing the end of this room and the “Intro to Logs” topic. In this final task, you’ll learn about two log analysis tools: Sigma and Yara. Sigma is a tool for structured log event description, enabling event detection, SIEM search creation, and threat identification. Yara, often used in malware analysis, is also valuable for log analysis, identifying patterns within logs. Sigma uses YAML rules, while Yara employs YAML-formatted rules with regular expressions for pattern matching. These tools enhance your log analysis capabilities.

Like always the task goes into more details and there are also rooms dedicated to these tools.

Conclusion

We have now completed this room and the entire Introduction to Logs section of the SOC Level Two learning path. In this room, we delved into the fundamental aspects of log analysis and gained the following insights:

Log files can be located in various directories, depending on the operating system and applications in use.
We learned practical log analysis techniques, including the use of grep, regular expressions, and log analysis tools like Sigma and Yara.
Regular expressions and tools such as CyberChef proved to be valuable in extracting specific information from log data.
We recognized that log analysis is a vital skill for purposes such as security, troubleshooting, and system monitoring.
