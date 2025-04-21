# Manage data for testing
* Test data in Robot framework
* Microsoft Excel (XLS/XLSX)

## 1. Test data in Robot framework
* Working with [Test template](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#test-templates)
```
*** Settings ***
Library    SeleniumLibrary
Test Template    Register process

*** Test Cases ***
Case 01   สมเกียรติ   30   0823456789   somkiat@xxx.com   12345678   กรุงเทพมหานคร   สมัครสมาชิกสำเร็จ
Case 02   somkiat   ${EMPTY}   ${EMPTY}   ${EMPTY}   ${EMPTY}   ${EMPTY}    กรุณากรอกภาษาไทยเท่านั้น


*** Keywords ***
Register process
    [Arguments]    ${name}  ${age}  ${phone}  ${email}  ${password}  ${address}  ${expected result}
    Log to console    ${name} ${age} ${phone} ${email} ${password} ${address}
    ผู้ใช้งานเข้าไปยังหน้า register
    ทำการกรอกข้อมูลที่จำเป็น  ${name}  ${age}  ${phone}  ${email}  ${password}  ${address}
    กดปุ่ม register
    ตรวจสอบผลการ register ต้องแสดงค่า ${expected result}


*** Keywords ***
ตรวจสอบผลการ register ต้องแสดงค่า ${expected result}
    Wait Until Element Is Visible   xpath://*[@id="root"]/div/div
    Wait Until Element Contains     xpath://*[@id="root"]/div/div    ${expected result}

กดปุ่ม register
    Click Element    xpath://*[@id="root"]/div/form/button

ทำการกรอกข้อมูลที่จำเป็น
    [Arguments]    ${name}  ${age}  ${phone}  ${email}  ${password}  ${address}
    Input Text    name:name       ${name}
    Input Text    name:age        ${age}
    Input Text    name:phone      ${phone}
    Input Text    name:email      ${email}
    Input Text    name:password   ${password}
    Input Text    name:address    ${address}

ผู้ใช้งานเข้าไปยังหน้า register
    Open Browser    url=http://188.166.229.149:8000/    
    ...    browser=chrome   
    ...    options=add_experimental_option("detach", True)
    Maximize Browser Window
```

## 2. Working with [DataDriver for Robot Framework](https://github.com/Snooz82/robotframework-datadriver)
* Working with file XLS/XLSX
  * [Usage](https://github.com/Snooz82/robotframework-datadriver/tree/main?tab=readme-ov-file#data-sources)
  * [Example file](https://docs.google.com/spreadsheets/d/1LB2DCgsIpKZ9elBGFNf-bdL2LmaPc-e4EBtVUwc3aBg/edit?usp=sharing)

### Install
```
# Windows
$pip install --upgrade robotframework-datadriver
$pip install robotframework-datadriver[XLS]

# Mac
$pip install --upgrade robotframework-datadriver
$pip install robotframework-datadriver\[XLS]
```

### Example test script
```
*** Settings ***
Library    SeleniumLibrary
Library    DataDriver    Register-data-test.xlsx
Test Template    Register process


*** Test Cases ***
Register flow


*** Keywords ***
Register process
    [Arguments]    ${name}  ${age}  ${phone}  ${email}  ${password}  ${address}  ${expected result}
    Log to console    ${name} ${age} ${phone} ${email} ${password} ${address}
    ผู้ใช้งานเข้าไปยังหน้า register
    ทำการกรอกข้อมูลที่จำเป็น  ${name}  ${age}  ${phone}  ${email}  ${password}  ${address}
    กดปุ่ม register
    ตรวจสอบผลการ register ต้องแสดงค่า ${expected result}


*** Keywords ***
ตรวจสอบผลการ register ต้องแสดงค่า ${expected result}
    Wait Until Element Is Visible   xpath://*[@id="root"]/div/div
    Wait Until Element Contains     xpath://*[@id="root"]/div/div    ${expected result}

กดปุ่ม register
    Click Element    xpath://*[@id="root"]/div/form/button

ทำการกรอกข้อมูลที่จำเป็น
    [Arguments]    ${name}  ${age}  ${phone}  ${email}  ${password}  ${address}
    Input Text    name:name       ${name}
    Input Text    name:age        ${age}
    Input Text    name:phone      ${phone}
    Input Text    name:email      ${email}
    Input Text    name:password   ${password}
    Input Text    name:address    ${address}

ผู้ใช้งานเข้าไปยังหน้า register
    Open Browser    url=http://188.166.229.149:8000/    
    ...    browser=chrome   
    ...    options=add_experimental_option("detach", True)
    Maximize Browser Window
```

