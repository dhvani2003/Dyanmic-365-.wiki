outputs('dyn_submissionid')?['body/_dyn_manager_value@OData.Community.Display.V1.FormattedValue']

triggerOutputs()?['body/_dyn_manager_value@OData.Community.Display.V1.FormattedValue']

body('When_a_Submission_row_is_added_,_modified_or_deleted')['_dyn_manager_value@OData.Community.Display.V1.FormattedValue']

Manager: outputs('Get_a_Contact_Entity_row_by_ID')?['body/_parentcustomerid_value@OData.Community.Display.V1.FormattedValue']

utcNow() convert => convertFromUtc(utcNow(),'India Standard Time','dd/MM/yyyy hh:mm tt')

Lookup Field : _dyn_status_ value 

Expand query : prefix => schema name (Get the Field logical name )   ex. dyn_Job($select = dyn_application)
               no prefix => Logical name (Get the Field logical name )   ex. Job($select = dyn_application)

list row => retrieve multiple row in flow
get row by id => retrieve the columns of a specific row when its unique ID is known

set lookup field => /entity logical name / Particular id or particular row id 

add(outputs('Get_Row_For_Contracts_Entity')?['body/new_totalbill'],triggerOutputs()?['body/dcrs_totalbill'])--------> addition 

or 
declare variable 
list row to all record get and apply to echa condition set the increment variable 

workflow -> workflows involve a series of steps and rules that automate a business process or task.

action ->  Actions in Dynamics 365 are a type of process

file attachment share to email -> base64(outputs('Download_a_file_or_an_image')?['body'])

Apply to each->when you have to go to each and every value in the array. 
Do until-> when you have to stop when the condition is satisfied.


pre-opertion -> when we use increse the field that timenot automatic increse use like varibale + 1
post-opertion -> when we use increse the field that time automatic increse not using like variable + 1


when mulitiple data store in one variable ->last(variables('multiple choices array'))

                                            outputs('Compose_2')['array']

                                            join(outputs('Compose_3'),',')
https://powerusers.microsoft.com/t5/Building-Flows/How-to-joint-multiple-string-with-comma-in-Apply-to-each-loop/m-p/833296#M116561


when action(Process) call plugin that time plugin code not work with target line it's just implement our logic 
when action(Process) call plugin that time plugin register create assmbly and when we create step that time set action name not oprations 



if we have these type of condition like : current date ago date (entity field) for example : current date is 12-04-2024 so i check if date is 4 day ago so 
addDay(utcNow(),-4)
addDays(items('Apply_to_each')?['dcrs_timesheetend'],-2)

if we have not get perfect date that time use these type of expression :
  dcrs_date ge @{date}  and dcrs_date lt '@{addDays(date,1)}' 
  dcrs_date ge @{outputs('Compose')}  and dcrs_date lt '@{addDays(outputs('Compose'),1)}' 

if we formate date in datetime column : formatDateTime(triggerOutputs()?['body/dcrs_timein'],'yyyy-MM-ddTHH:mm:ssZ')

                                        formatDateTime(triggerOutputs()?['body/dcrs_timein'],'yyyy-MM-dd')

					formatDateTime(triggerOutputs()?['body/dcrs_timein'])

                    