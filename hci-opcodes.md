# Bluetooth HCI Opcode → OGF/OCF Mapping

All 339 HCI commands (Bluetooth Core Spec 6.x), sorted by opcode. `opcode = (OGF << 10) | OCF`. **Wire (LE)** = byte order in an actual HCI command packet (little-endian).

**Spec:** [Host Controller Interface Functional Specification, Vol 4, Part E](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-62/out/en/host-controller-interface/host-controller-interface-functional-specification.html) — sections by group: §7.1 Link Control · §7.2 Link Policy · §7.3 Controller & Baseband · §7.4 Informational · §7.5 Status · §7.6 Testing · §7.8 LE Controller.

| Opcode | OGF | OCF | Wire (LE) | Name | Group |
|--------|----:|----:|-----------|------|-------|
| 0x0401 | 1 | 1 | `01 04` | HCI_Inquiry | Link Control |
| 0x0402 | 1 | 2 | `02 04` | HCI_Inquiry_Cancel | Link Control |
| 0x0403 | 1 | 3 | `03 04` | HCI_Periodic_Inquiry_Mode | Link Control |
| 0x0404 | 1 | 4 | `04 04` | HCI_Exit_Periodic_Inquiry_Mode | Link Control |
| 0x0405 | 1 | 5 | `05 04` | HCI_Create_Connection | Link Control |
| 0x0406 | 1 | 6 | `06 04` | HCI_Disconnect | Link Control |
| 0x0408 | 1 | 8 | `08 04` | HCI_Create_Connection_Cancel | Link Control |
| 0x0409 | 1 | 9 | `09 04` | HCI_Accept_Connection_Request | Link Control |
| 0x040A | 1 | 10 | `0A 04` | HCI_Reject_Connection_Request | Link Control |
| 0x040B | 1 | 11 | `0B 04` | HCI_Link_Key_Request_Reply | Link Control |
| 0x040C | 1 | 12 | `0C 04` | HCI_Link_Key_Request_Negative_Reply | Link Control |
| 0x040D | 1 | 13 | `0D 04` | HCI_PIN_Code_Request_Reply | Link Control |
| 0x040E | 1 | 14 | `0E 04` | HCI_PIN_Code_Request_Negative_Reply | Link Control |
| 0x040F | 1 | 15 | `0F 04` | HCI_Change_Connection_Packet_Type | Link Control |
| 0x0411 | 1 | 17 | `11 04` | HCI_Authentication_Requested | Link Control |
| 0x0413 | 1 | 19 | `13 04` | HCI_Set_Connection_Encryption | Link Control |
| 0x0415 | 1 | 21 | `15 04` | HCI_Change_Connection_Link_Key | Link Control |
| 0x0417 | 1 | 23 | `17 04` | HCI_Link_Key_Selection | Link Control |
| 0x0419 | 1 | 25 | `19 04` | HCI_Remote_Name_Request | Link Control |
| 0x041A | 1 | 26 | `1A 04` | HCI_Remote_Name_Request_Cancel | Link Control |
| 0x041B | 1 | 27 | `1B 04` | HCI_Read_Remote_Supported_Features | Link Control |
| 0x041C | 1 | 28 | `1C 04` | HCI_Read_Remote_Extended_Features | Link Control |
| 0x041D | 1 | 29 | `1D 04` | HCI_Read_Remote_Version_Information | Link Control |
| 0x041F | 1 | 31 | `1F 04` | HCI_Read_Clock_Offset | Link Control |
| 0x0420 | 1 | 32 | `20 04` | HCI_Read_LMP_Handle | Link Control |
| 0x0428 | 1 | 40 | `28 04` | HCI_Setup_Synchronous_Connection | Link Control |
| 0x0429 | 1 | 41 | `29 04` | HCI_Accept_Synchronous_Connection_Request | Link Control |
| 0x042A | 1 | 42 | `2A 04` | HCI_Reject_Synchronous_Connection_Request | Link Control |
| 0x042B | 1 | 43 | `2B 04` | HCI_IO_Capability_Request_Reply | Link Control |
| 0x042C | 1 | 44 | `2C 04` | HCI_User_Confirmation_Request_Reply | Link Control |
| 0x042D | 1 | 45 | `2D 04` | HCI_User_Confirmation_Request_Negative_Reply | Link Control |
| 0x042E | 1 | 46 | `2E 04` | HCI_User_Passkey_Request_Reply | Link Control |
| 0x042F | 1 | 47 | `2F 04` | HCI_User_Passkey_Request_Negative_Reply | Link Control |
| 0x0430 | 1 | 48 | `30 04` | HCI_Remote_OOB_Data_Request_Reply | Link Control |
| 0x0433 | 1 | 51 | `33 04` | HCI_Remote_OOB_Data_Request_Negative_Reply | Link Control |
| 0x0434 | 1 | 52 | `34 04` | HCI_IO_Capability_Request_Negative_Reply | Link Control |
| 0x043D | 1 | 61 | `3D 04` | HCI_Enhanced_Setup_Synchronous_Connection | Link Control |
| 0x043E | 1 | 62 | `3E 04` | HCI_Enhanced_Accept_Synchronous_Connection_Request | Link Control |
| 0x043F | 1 | 63 | `3F 04` | HCI_Truncated_Page | Link Control |
| 0x0440 | 1 | 64 | `40 04` | HCI_Truncated_Page_Cancel | Link Control |
| 0x0441 | 1 | 65 | `41 04` | HCI_Set_Connectionless_Peripheral_Broadcast | Link Control |
| 0x0442 | 1 | 66 | `42 04` | HCI_Set_Connectionless_Peripheral_Broadcast_Receive | Link Control |
| 0x0443 | 1 | 67 | `43 04` | HCI_Start_Synchronization_Train | Link Control |
| 0x0444 | 1 | 68 | `44 04` | HCI_Receive_Synchronization_Train | Link Control |
| 0x0445 | 1 | 69 | `45 04` | HCI_Remote_OOB_Extended_Data_Request_Reply | Link Control |
| 0x0801 | 2 | 1 | `01 08` | HCI_Hold_Mode | Link Policy |
| 0x0803 | 2 | 3 | `03 08` | HCI_Sniff_Mode | Link Policy |
| 0x0804 | 2 | 4 | `04 08` | HCI_Exit_Sniff_Mode | Link Policy |
| 0x0807 | 2 | 7 | `07 08` | HCI_Qos_Setup | Link Policy |
| 0x0809 | 2 | 9 | `09 08` | HCI_Role_Discovery | Link Policy |
| 0x080B | 2 | 11 | `0B 08` | HCI_Switch_Role | Link Policy |
| 0x080C | 2 | 12 | `0C 08` | HCI_Read_Link_Policy_Settings | Link Policy |
| 0x080D | 2 | 13 | `0D 08` | HCI_Write_Link_Policy_Settings | Link Policy |
| 0x080E | 2 | 14 | `0E 08` | HCI_Read_Default_Link_Policy_Settings | Link Policy |
| 0x080F | 2 | 15 | `0F 08` | HCI_Write_Default_Link_Policy_Settings | Link Policy |
| 0x0810 | 2 | 16 | `10 08` | HCI_Flow_Specification | Link Policy |
| 0x0811 | 2 | 17 | `11 08` | HCI_Sniff_Subrating | Link Policy |
| 0x0C01 | 3 | 1 | `01 0C` | HCI_Set_Event_Mask | Controller & Baseband |
| 0x0C03 | 3 | 3 | `03 0C` | HCI_Reset | Controller & Baseband |
| 0x0C05 | 3 | 5 | `05 0C` | HCI_Set_Event_Filter | Controller & Baseband |
| 0x0C08 | 3 | 8 | `08 0C` | HCI_Flush | Controller & Baseband |
| 0x0C09 | 3 | 9 | `09 0C` | HCI_Read_PIN_Type | Controller & Baseband |
| 0x0C0A | 3 | 10 | `0A 0C` | HCI_Write_PIN_Type | Controller & Baseband |
| 0x0C0D | 3 | 13 | `0D 0C` | HCI_Read_Stored_Link_Key | Controller & Baseband |
| 0x0C11 | 3 | 17 | `11 0C` | HCI_Write_Stored_Link_Key | Controller & Baseband |
| 0x0C12 | 3 | 18 | `12 0C` | HCI_Delete_Stored_Link_Key | Controller & Baseband |
| 0x0C13 | 3 | 19 | `13 0C` | HCI_Write_Local_Name | Controller & Baseband |
| 0x0C14 | 3 | 20 | `14 0C` | HCI_Read_Local_Name | Controller & Baseband |
| 0x0C15 | 3 | 21 | `15 0C` | HCI_Read_Connection_Accept_Timeout | Controller & Baseband |
| 0x0C16 | 3 | 22 | `16 0C` | HCI_Write_Connection_Accept_Timeout | Controller & Baseband |
| 0x0C17 | 3 | 23 | `17 0C` | HCI_Read_Page_Timeout | Controller & Baseband |
| 0x0C18 | 3 | 24 | `18 0C` | HCI_Write_Page_Timeout | Controller & Baseband |
| 0x0C19 | 3 | 25 | `19 0C` | HCI_Read_Scan_Enable | Controller & Baseband |
| 0x0C1A | 3 | 26 | `1A 0C` | HCI_Write_Scan_Enable | Controller & Baseband |
| 0x0C1B | 3 | 27 | `1B 0C` | HCI_Read_Page_Scan_Activity | Controller & Baseband |
| 0x0C1C | 3 | 28 | `1C 0C` | HCI_Write_Page_Scan_Activity | Controller & Baseband |
| 0x0C1D | 3 | 29 | `1D 0C` | HCI_Read_Inquiry_Scan_Activity | Controller & Baseband |
| 0x0C1E | 3 | 30 | `1E 0C` | HCI_Write_Inquiry_Scan_Activity | Controller & Baseband |
| 0x0C1F | 3 | 31 | `1F 0C` | HCI_Read_Authentication_Enable | Controller & Baseband |
| 0x0C20 | 3 | 32 | `20 0C` | HCI_Write_Authentication_Enable | Controller & Baseband |
| 0x0C23 | 3 | 35 | `23 0C` | HCI_Read_Class_Of_Device | Controller & Baseband |
| 0x0C24 | 3 | 36 | `24 0C` | HCI_Write_Class_Of_Device | Controller & Baseband |
| 0x0C25 | 3 | 37 | `25 0C` | HCI_Read_Voice_Setting | Controller & Baseband |
| 0x0C26 | 3 | 38 | `26 0C` | HCI_Write_Voice_Setting | Controller & Baseband |
| 0x0C27 | 3 | 39 | `27 0C` | HCI_Read_Automatic_Flush_Timeout | Controller & Baseband |
| 0x0C28 | 3 | 40 | `28 0C` | HCI_Write_Automatic_Flush_Timeout | Controller & Baseband |
| 0x0C29 | 3 | 41 | `29 0C` | HCI_Read_NUM_Broadcast_Retransmissions | Controller & Baseband |
| 0x0C2A | 3 | 42 | `2A 0C` | HCI_Write_NUM_Broadcast_Retransmissions | Controller & Baseband |
| 0x0C2B | 3 | 43 | `2B 0C` | HCI_Read_Hold_Mode_Activity | Controller & Baseband |
| 0x0C2C | 3 | 44 | `2C 0C` | HCI_Write_Hold_Mode_Activity | Controller & Baseband |
| 0x0C2D | 3 | 45 | `2D 0C` | HCI_Read_Transmit_Power_Level | Controller & Baseband |
| 0x0C2E | 3 | 46 | `2E 0C` | HCI_Read_Synchronous_Flow_Control_Enable | Controller & Baseband |
| 0x0C2F | 3 | 47 | `2F 0C` | HCI_Write_Synchronous_Flow_Control_Enable | Controller & Baseband |
| 0x0C31 | 3 | 49 | `31 0C` | HCI_Set_Controller_To_Host_Flow_Control | Controller & Baseband |
| 0x0C33 | 3 | 51 | `33 0C` | HCI_Host_Buffer_Size | Controller & Baseband |
| 0x0C35 | 3 | 53 | `35 0C` | HCI_Host_Number_Of_Completed_Packets | Controller & Baseband |
| 0x0C36 | 3 | 54 | `36 0C` | HCI_Read_Link_Supervision_Timeout | Controller & Baseband |
| 0x0C37 | 3 | 55 | `37 0C` | HCI_Write_Link_Supervision_Timeout | Controller & Baseband |
| 0x0C38 | 3 | 56 | `38 0C` | HCI_Read_Number_Of_Supported_Iac | Controller & Baseband |
| 0x0C39 | 3 | 57 | `39 0C` | HCI_Read_Current_Iac_Lap | Controller & Baseband |
| 0x0C3A | 3 | 58 | `3A 0C` | HCI_Write_Current_Iac_Lap | Controller & Baseband |
| 0x0C3F | 3 | 63 | `3F 0C` | HCI_Set_AFH_Host_Channel_Classification | Controller & Baseband |
| 0x0C42 | 3 | 66 | `42 0C` | HCI_Read_Inquiry_Scan_Type | Controller & Baseband |
| 0x0C43 | 3 | 67 | `43 0C` | HCI_Write_Inquiry_Scan_Type | Controller & Baseband |
| 0x0C44 | 3 | 68 | `44 0C` | HCI_Read_Inquiry_Mode | Controller & Baseband |
| 0x0C45 | 3 | 69 | `45 0C` | HCI_Write_Inquiry_Mode | Controller & Baseband |
| 0x0C46 | 3 | 70 | `46 0C` | HCI_Read_Page_Scan_Type | Controller & Baseband |
| 0x0C47 | 3 | 71 | `47 0C` | HCI_Write_Page_Scan_Type | Controller & Baseband |
| 0x0C48 | 3 | 72 | `48 0C` | HCI_Read_AFH_Channel_Assessment_Mode | Controller & Baseband |
| 0x0C49 | 3 | 73 | `49 0C` | HCI_Write_AFH_Channel_Assessment_Mode | Controller & Baseband |
| 0x0C51 | 3 | 81 | `51 0C` | HCI_Read_Extended_Inquiry_Response | Controller & Baseband |
| 0x0C52 | 3 | 82 | `52 0C` | HCI_Write_Extended_Inquiry_Response | Controller & Baseband |
| 0x0C53 | 3 | 83 | `53 0C` | HCI_Refresh_Encryption_Key | Controller & Baseband |
| 0x0C55 | 3 | 85 | `55 0C` | HCI_Read_Simple_Pairing_Mode | Controller & Baseband |
| 0x0C56 | 3 | 86 | `56 0C` | HCI_Write_Simple_Pairing_Mode | Controller & Baseband |
| 0x0C57 | 3 | 87 | `57 0C` | HCI_Read_Local_OOB_Data | Controller & Baseband |
| 0x0C58 | 3 | 88 | `58 0C` | HCI_Read_Inquiry_Response_Transmit_Power_Level | Controller & Baseband |
| 0x0C59 | 3 | 89 | `59 0C` | HCI_Write_Inquiry_Transmit_Power_Level | Controller & Baseband |
| 0x0C5A | 3 | 90 | `5A 0C` | HCI_Read_Default_Erroneous_Data_Reporting | Controller & Baseband |
| 0x0C5B | 3 | 91 | `5B 0C` | HCI_Write_Default_Erroneous_Data_Reporting | Controller & Baseband |
| 0x0C5F | 3 | 95 | `5F 0C` | HCI_Enhanced_Flush | Controller & Baseband |
| 0x0C60 | 3 | 96 | `60 0C` | HCI_Send_Keypress_Notification | Controller & Baseband |
| 0x0C63 | 3 | 99 | `63 0C` | HCI_Set_Event_Mask_Page_2 | Controller & Baseband |
| 0x0C66 | 3 | 102 | `66 0C` | HCI_Read_Flow_Control_Mode | Controller & Baseband |
| 0x0C67 | 3 | 103 | `67 0C` | HCI_Write_Flow_Control_Mode | Controller & Baseband |
| 0x0C68 | 3 | 104 | `68 0C` | HCI_Read_Enhanced_Transmit_Power_Level | Controller & Baseband |
| 0x0C6C | 3 | 108 | `6C 0C` | HCI_Read_LE_Host_Support | Controller & Baseband |
| 0x0C6D | 3 | 109 | `6D 0C` | HCI_Write_LE_Host_Support | Controller & Baseband |
| 0x0C6E | 3 | 110 | `6E 0C` | HCI_Set_Mws_Channel_Parameters | Controller & Baseband |
| 0x0C6F | 3 | 111 | `6F 0C` | HCI_Set_External_Frame_Configuration | Controller & Baseband |
| 0x0C70 | 3 | 112 | `70 0C` | HCI_Set_Mws_Signaling | Controller & Baseband |
| 0x0C71 | 3 | 113 | `71 0C` | HCI_Set_Mws_Transport_Layer | Controller & Baseband |
| 0x0C72 | 3 | 114 | `72 0C` | HCI_Set_Mws_Scan_Frequency_Table | Controller & Baseband |
| 0x0C73 | 3 | 115 | `73 0C` | HCI_Set_Mws_Pattern_Configuration | Controller & Baseband |
| 0x0C74 | 3 | 116 | `74 0C` | HCI_Set_Reserved_Lt_ADDR | Controller & Baseband |
| 0x0C75 | 3 | 117 | `75 0C` | HCI_Delete_Reserved_Lt_ADDR | Controller & Baseband |
| 0x0C76 | 3 | 118 | `76 0C` | HCI_Set_Connectionless_Peripheral_Broadcast_Data | Controller & Baseband |
| 0x0C77 | 3 | 119 | `77 0C` | HCI_Read_Synchronization_Train_Parameters | Controller & Baseband |
| 0x0C78 | 3 | 120 | `78 0C` | HCI_Write_Synchronization_Train_Parameters | Controller & Baseband |
| 0x0C79 | 3 | 121 | `79 0C` | HCI_Read_Secure_Connections_Host_Support | Controller & Baseband |
| 0x0C7A | 3 | 122 | `7A 0C` | HCI_Write_Secure_Connections_Host_Support | Controller & Baseband |
| 0x0C7B | 3 | 123 | `7B 0C` | HCI_Read_Authenticated_Payload_Timeout | Controller & Baseband |
| 0x0C7C | 3 | 124 | `7C 0C` | HCI_Write_Authenticated_Payload_Timeout | Controller & Baseband |
| 0x0C7D | 3 | 125 | `7D 0C` | HCI_Read_Local_OOB_Extended_Data | Controller & Baseband |
| 0x0C7E | 3 | 126 | `7E 0C` | HCI_Read_Extended_Page_Timeout | Controller & Baseband |
| 0x0C7F | 3 | 127 | `7F 0C` | HCI_Write_Extended_Page_Timeout | Controller & Baseband |
| 0x0C80 | 3 | 128 | `80 0C` | HCI_Read_Extended_Inquiry_Length | Controller & Baseband |
| 0x0C81 | 3 | 129 | `81 0C` | HCI_Write_Extended_Inquiry_Length | Controller & Baseband |
| 0x0C82 | 3 | 130 | `82 0C` | HCI_Set_Ecosystem_Base_Interval | Controller & Baseband |
| 0x0C83 | 3 | 131 | `83 0C` | HCI_Configure_Data_Path | Controller & Baseband |
| 0x0C84 | 3 | 132 | `84 0C` | HCI_Set_Min_Encryption_Key_Size | Controller & Baseband |
| 0x1001 | 4 | 1 | `01 10` | HCI_Read_Local_Version_Information | Informational Parameters |
| 0x1002 | 4 | 2 | `02 10` | HCI_Read_Local_Supported_Commands | Informational Parameters |
| 0x1003 | 4 | 3 | `03 10` | HCI_Read_Local_Supported_Features | Informational Parameters |
| 0x1004 | 4 | 4 | `04 10` | HCI_Read_Local_Extended_Features | Informational Parameters |
| 0x1005 | 4 | 5 | `05 10` | HCI_Read_Buffer_Size | Informational Parameters |
| 0x1009 | 4 | 9 | `09 10` | HCI_Read_BD_ADDR | Informational Parameters |
| 0x100A | 4 | 10 | `0A 10` | HCI_Read_Data_Block_Size | Informational Parameters |
| 0x100B | 4 | 11 | `0B 10` | HCI_Read_Local_Supported_Codecs | Informational Parameters |
| 0x100C | 4 | 12 | `0C 10` | HCI_Read_Local_Simple_Pairing_Options | Informational Parameters |
| 0x100D | 4 | 13 | `0D 10` | HCI_Read_Local_Supported_Codecs_V2 | Informational Parameters |
| 0x100E | 4 | 14 | `0E 10` | HCI_Read_Local_Supported_Codec_Capabilities | Informational Parameters |
| 0x100F | 4 | 15 | `0F 10` | HCI_Read_Local_Supported_Controller_Delay | Informational Parameters |
| 0x1401 | 5 | 1 | `01 14` | HCI_Read_Failed_Contact_Counter | Status Parameters |
| 0x1402 | 5 | 2 | `02 14` | HCI_Reset_Failed_Contact_Counter | Status Parameters |
| 0x1403 | 5 | 3 | `03 14` | HCI_Read_Link_Quality | Status Parameters |
| 0x1405 | 5 | 5 | `05 14` | HCI_Read_RSSI | Status Parameters |
| 0x1406 | 5 | 6 | `06 14` | HCI_Read_AFH_Channel_Map | Status Parameters |
| 0x1407 | 5 | 7 | `07 14` | HCI_Read_Clock | Status Parameters |
| 0x1408 | 5 | 8 | `08 14` | HCI_Read_Encryption_Key_Size | Status Parameters |
| 0x140C | 5 | 12 | `0C 14` | HCI_Get_Mws_Transport_Layer_Configuration | Status Parameters |
| 0x140D | 5 | 13 | `0D 14` | HCI_Set_Triggered_Clock_Capture | Status Parameters |
| 0x1801 | 6 | 1 | `01 18` | HCI_Read_Loopback_Mode | Testing |
| 0x1802 | 6 | 2 | `02 18` | HCI_Write_Loopback_Mode | Testing |
| 0x1803 | 6 | 3 | `03 18` | HCI_Enable_Device_Under_Test_Mode | Testing |
| 0x1804 | 6 | 4 | `04 18` | HCI_Write_Simple_Pairing_Debug_Mode | Testing |
| 0x180A | 6 | 10 | `0A 18` | HCI_Write_Secure_Connections_Test_Mode | Testing |
| 0x2001 | 8 | 1 | `01 20` | HCI_LE_Set_Event_Mask | LE Controller |
| 0x2002 | 8 | 2 | `02 20` | HCI_LE_Read_Buffer_Size | LE Controller |
| 0x2003 | 8 | 3 | `03 20` | HCI_LE_Read_Local_Supported_Features | LE Controller |
| 0x2005 | 8 | 5 | `05 20` | HCI_LE_Set_Random_Address | LE Controller |
| 0x2006 | 8 | 6 | `06 20` | HCI_LE_Set_Advertising_Parameters | LE Controller |
| 0x2007 | 8 | 7 | `07 20` | HCI_LE_Read_Advertising_Physical_Channel_TX_Power | LE Controller |
| 0x2008 | 8 | 8 | `08 20` | HCI_LE_Set_Advertising_Data | LE Controller |
| 0x2009 | 8 | 9 | `09 20` | HCI_LE_Set_Scan_Response_Data | LE Controller |
| 0x200A | 8 | 10 | `0A 20` | HCI_LE_Set_Advertising_Enable | LE Controller |
| 0x200B | 8 | 11 | `0B 20` | HCI_LE_Set_Scan_Parameters | LE Controller |
| 0x200C | 8 | 12 | `0C 20` | HCI_LE_Set_Scan_Enable | LE Controller |
| 0x200D | 8 | 13 | `0D 20` | HCI_LE_Create_Connection | LE Controller |
| 0x200E | 8 | 14 | `0E 20` | HCI_LE_Create_Connection_Cancel | LE Controller |
| 0x200F | 8 | 15 | `0F 20` | HCI_LE_Read_Filter_Accept_List_Size | LE Controller |
| 0x2010 | 8 | 16 | `10 20` | HCI_LE_Clear_Filter_Accept_List | LE Controller |
| 0x2011 | 8 | 17 | `11 20` | HCI_LE_Add_Device_To_Filter_Accept_List | LE Controller |
| 0x2012 | 8 | 18 | `12 20` | HCI_LE_Remove_Device_From_Filter_Accept_List | LE Controller |
| 0x2013 | 8 | 19 | `13 20` | HCI_LE_Connection_Update | LE Controller |
| 0x2014 | 8 | 20 | `14 20` | HCI_LE_Set_Host_Channel_Classification | LE Controller |
| 0x2015 | 8 | 21 | `15 20` | HCI_LE_Read_Channel_Map | LE Controller |
| 0x2016 | 8 | 22 | `16 20` | HCI_LE_Read_Remote_Features | LE Controller |
| 0x2017 | 8 | 23 | `17 20` | HCI_LE_Encrypt | LE Controller |
| 0x2018 | 8 | 24 | `18 20` | HCI_LE_Rand | LE Controller |
| 0x2019 | 8 | 25 | `19 20` | HCI_LE_Enable_Encryption | LE Controller |
| 0x201A | 8 | 26 | `1A 20` | HCI_LE_Long_Term_Key_Request_Reply | LE Controller |
| 0x201B | 8 | 27 | `1B 20` | HCI_LE_Long_Term_Key_Request_Negative_Reply | LE Controller |
| 0x201C | 8 | 28 | `1C 20` | HCI_LE_Read_Supported_States | LE Controller |
| 0x201D | 8 | 29 | `1D 20` | HCI_LE_Receiver_Test | LE Controller |
| 0x201E | 8 | 30 | `1E 20` | HCI_LE_Transmitter_Test | LE Controller |
| 0x201F | 8 | 31 | `1F 20` | HCI_LE_Test_End | LE Controller |
| 0x2020 | 8 | 32 | `20 20` | HCI_LE_Remote_Connection_Parameter_Request_Reply | LE Controller |
| 0x2021 | 8 | 33 | `21 20` | HCI_LE_Remote_Connection_Parameter_Request_Negative_Reply | LE Controller |
| 0x2022 | 8 | 34 | `22 20` | HCI_LE_Set_Data_Length | LE Controller |
| 0x2023 | 8 | 35 | `23 20` | HCI_LE_Read_Suggested_Default_Data_Length | LE Controller |
| 0x2024 | 8 | 36 | `24 20` | HCI_LE_Write_Suggested_Default_Data_Length | LE Controller |
| 0x2025 | 8 | 37 | `25 20` | HCI_LE_Read_Local_P_256_Public_Key | LE Controller |
| 0x2026 | 8 | 38 | `26 20` | HCI_LE_Generate_Dhkey | LE Controller |
| 0x2027 | 8 | 39 | `27 20` | HCI_LE_Add_Device_To_Resolving_List | LE Controller |
| 0x2028 | 8 | 40 | `28 20` | HCI_LE_Remove_Device_From_Resolving_List | LE Controller |
| 0x2029 | 8 | 41 | `29 20` | HCI_LE_Clear_Resolving_List | LE Controller |
| 0x202A | 8 | 42 | `2A 20` | HCI_LE_Read_Resolving_List_Size | LE Controller |
| 0x202B | 8 | 43 | `2B 20` | HCI_LE_Read_Peer_Resolvable_Address | LE Controller |
| 0x202C | 8 | 44 | `2C 20` | HCI_LE_Read_Local_Resolvable_Address | LE Controller |
| 0x202D | 8 | 45 | `2D 20` | HCI_LE_Set_Address_Resolution_Enable | LE Controller |
| 0x202E | 8 | 46 | `2E 20` | HCI_LE_Set_Resolvable_Private_Address_Timeout | LE Controller |
| 0x202F | 8 | 47 | `2F 20` | HCI_LE_Read_Maximum_Data_Length | LE Controller |
| 0x2030 | 8 | 48 | `30 20` | HCI_LE_Read_PHY | LE Controller |
| 0x2031 | 8 | 49 | `31 20` | HCI_LE_Set_Default_PHY | LE Controller |
| 0x2032 | 8 | 50 | `32 20` | HCI_LE_Set_PHY | LE Controller |
| 0x2033 | 8 | 51 | `33 20` | HCI_LE_Receiver_Test_V2 | LE Controller |
| 0x2034 | 8 | 52 | `34 20` | HCI_LE_Transmitter_Test_V2 | LE Controller |
| 0x2035 | 8 | 53 | `35 20` | HCI_LE_Set_Advertising_Set_Random_Address | LE Controller |
| 0x2036 | 8 | 54 | `36 20` | HCI_LE_Set_Extended_Advertising_Parameters | LE Controller |
| 0x2037 | 8 | 55 | `37 20` | HCI_LE_Set_Extended_Advertising_Data | LE Controller |
| 0x2038 | 8 | 56 | `38 20` | HCI_LE_Set_Extended_Scan_Response_Data | LE Controller |
| 0x2039 | 8 | 57 | `39 20` | HCI_LE_Set_Extended_Advertising_Enable | LE Controller |
| 0x203A | 8 | 58 | `3A 20` | HCI_LE_Read_Maximum_Advertising_Data_Length | LE Controller |
| 0x203B | 8 | 59 | `3B 20` | HCI_LE_Read_Number_Of_Supported_Advertising_Sets | LE Controller |
| 0x203C | 8 | 60 | `3C 20` | HCI_LE_Remove_Advertising_Set | LE Controller |
| 0x203D | 8 | 61 | `3D 20` | HCI_LE_Clear_Advertising_Sets | LE Controller |
| 0x203E | 8 | 62 | `3E 20` | HCI_LE_Set_Periodic_Advertising_Parameters | LE Controller |
| 0x203F | 8 | 63 | `3F 20` | HCI_LE_Set_Periodic_Advertising_Data | LE Controller |
| 0x2040 | 8 | 64 | `40 20` | HCI_LE_Set_Periodic_Advertising_Enable | LE Controller |
| 0x2041 | 8 | 65 | `41 20` | HCI_LE_Set_Extended_Scan_Parameters | LE Controller |
| 0x2042 | 8 | 66 | `42 20` | HCI_LE_Set_Extended_Scan_Enable | LE Controller |
| 0x2043 | 8 | 67 | `43 20` | HCI_LE_Extended_Create_Connection | LE Controller |
| 0x2044 | 8 | 68 | `44 20` | HCI_LE_Periodic_Advertising_Create_Sync | LE Controller |
| 0x2045 | 8 | 69 | `45 20` | HCI_LE_Periodic_Advertising_Create_Sync_Cancel | LE Controller |
| 0x2046 | 8 | 70 | `46 20` | HCI_LE_Periodic_Advertising_Terminate_Sync | LE Controller |
| 0x2047 | 8 | 71 | `47 20` | HCI_LE_Add_Device_To_Periodic_Advertiser_List | LE Controller |
| 0x2048 | 8 | 72 | `48 20` | HCI_LE_Remove_Device_From_Periodic_Advertiser_List | LE Controller |
| 0x2049 | 8 | 73 | `49 20` | HCI_LE_Clear_Periodic_Advertiser_List | LE Controller |
| 0x204A | 8 | 74 | `4A 20` | HCI_LE_Read_Periodic_Advertiser_List_Size | LE Controller |
| 0x204B | 8 | 75 | `4B 20` | HCI_LE_Read_Transmit_Power | LE Controller |
| 0x204C | 8 | 76 | `4C 20` | HCI_LE_Read_Rf_Path_Compensation | LE Controller |
| 0x204D | 8 | 77 | `4D 20` | HCI_LE_Write_Rf_Path_Compensation | LE Controller |
| 0x204E | 8 | 78 | `4E 20` | HCI_LE_Set_Privacy_Mode | LE Controller |
| 0x204F | 8 | 79 | `4F 20` | HCI_LE_Receiver_Test_V3 | LE Controller |
| 0x2050 | 8 | 80 | `50 20` | HCI_LE_Transmitter_Test_V3 | LE Controller |
| 0x2051 | 8 | 81 | `51 20` | HCI_LE_Set_Connectionless_CTE_Transmit_Parameters | LE Controller |
| 0x2052 | 8 | 82 | `52 20` | HCI_LE_Set_Connectionless_CTE_Transmit_Enable | LE Controller |
| 0x2053 | 8 | 83 | `53 20` | HCI_LE_Set_Connectionless_IQ_Sampling_Enable | LE Controller |
| 0x2054 | 8 | 84 | `54 20` | HCI_LE_Set_Connection_CTE_Receive_Parameters | LE Controller |
| 0x2055 | 8 | 85 | `55 20` | HCI_LE_Set_Connection_CTE_Transmit_Parameters | LE Controller |
| 0x2056 | 8 | 86 | `56 20` | HCI_LE_Connection_CTE_Request_Enable | LE Controller |
| 0x2057 | 8 | 87 | `57 20` | HCI_LE_Connection_CTE_Response_Enable | LE Controller |
| 0x2058 | 8 | 88 | `58 20` | HCI_LE_Read_Antenna_Information | LE Controller |
| 0x2059 | 8 | 89 | `59 20` | HCI_LE_Set_Periodic_Advertising_Receive_Enable | LE Controller |
| 0x205A | 8 | 90 | `5A 20` | HCI_LE_Periodic_Advertising_Sync_Transfer | LE Controller |
| 0x205B | 8 | 91 | `5B 20` | HCI_LE_Periodic_Advertising_Set_Info_Transfer | LE Controller |
| 0x205C | 8 | 92 | `5C 20` | HCI_LE_Set_Periodic_Advertising_Sync_Transfer_Parameters | LE Controller |
| 0x205D | 8 | 93 | `5D 20` | HCI_LE_Set_Default_Periodic_Advertising_Sync_Transfer_Parameters | LE Controller |
| 0x205E | 8 | 94 | `5E 20` | HCI_LE_Generate_Dhkey_V2 | LE Controller |
| 0x205F | 8 | 95 | `5F 20` | HCI_LE_Modify_Sleep_Clock_Accuracy | LE Controller |
| 0x2060 | 8 | 96 | `60 20` | HCI_LE_Read_Buffer_Size_V2 | LE Controller |
| 0x2061 | 8 | 97 | `61 20` | HCI_LE_Read_ISO_TX_Sync | LE Controller |
| 0x2062 | 8 | 98 | `62 20` | HCI_LE_Set_Cig_Parameters | LE Controller |
| 0x2063 | 8 | 99 | `63 20` | HCI_LE_Set_Cig_Parameters_Test | LE Controller |
| 0x2064 | 8 | 100 | `64 20` | HCI_LE_Create_CIS | LE Controller |
| 0x2065 | 8 | 101 | `65 20` | HCI_LE_Remove_Cig | LE Controller |
| 0x2066 | 8 | 102 | `66 20` | HCI_LE_Accept_CIS_Request | LE Controller |
| 0x2067 | 8 | 103 | `67 20` | HCI_LE_Reject_CIS_Request | LE Controller |
| 0x2068 | 8 | 104 | `68 20` | HCI_LE_Create_BIG | LE Controller |
| 0x2069 | 8 | 105 | `69 20` | HCI_LE_Create_BIG_Test | LE Controller |
| 0x206A | 8 | 106 | `6A 20` | HCI_LE_Terminate_BIG | LE Controller |
| 0x206B | 8 | 107 | `6B 20` | HCI_LE_BIG_Create_Sync | LE Controller |
| 0x206C | 8 | 108 | `6C 20` | HCI_LE_BIG_Terminate_Sync | LE Controller |
| 0x206D | 8 | 109 | `6D 20` | HCI_LE_Request_Peer_Sca | LE Controller |
| 0x206E | 8 | 110 | `6E 20` | HCI_LE_Setup_ISO_Data_Path | LE Controller |
| 0x206F | 8 | 111 | `6F 20` | HCI_LE_Remove_ISO_Data_Path | LE Controller |
| 0x2070 | 8 | 112 | `70 20` | HCI_LE_ISO_Transmit_Test | LE Controller |
| 0x2071 | 8 | 113 | `71 20` | HCI_LE_ISO_Receive_Test | LE Controller |
| 0x2072 | 8 | 114 | `72 20` | HCI_LE_ISO_Read_Test_Counters | LE Controller |
| 0x2073 | 8 | 115 | `73 20` | HCI_LE_ISO_Test_End | LE Controller |
| 0x2074 | 8 | 116 | `74 20` | HCI_LE_Set_Host_Feature | LE Controller |
| 0x2075 | 8 | 117 | `75 20` | HCI_LE_Read_ISO_Link_Quality | LE Controller |
| 0x2076 | 8 | 118 | `76 20` | HCI_LE_Enhanced_Read_Transmit_Power_Level | LE Controller |
| 0x2077 | 8 | 119 | `77 20` | HCI_LE_Read_Remote_Transmit_Power_Level | LE Controller |
| 0x2078 | 8 | 120 | `78 20` | HCI_LE_Set_Path_Loss_Reporting_Parameters | LE Controller |
| 0x2079 | 8 | 121 | `79 20` | HCI_LE_Set_Path_Loss_Reporting_Enable | LE Controller |
| 0x207A | 8 | 122 | `7A 20` | HCI_LE_Set_Transmit_Power_Reporting_Enable | LE Controller |
| 0x207B | 8 | 123 | `7B 20` | HCI_LE_Transmitter_Test_V4 | LE Controller |
| 0x207C | 8 | 124 | `7C 20` | HCI_LE_Set_Data_Related_Address_Changes | LE Controller |
| 0x207D | 8 | 125 | `7D 20` | HCI_LE_Set_Default_Subrate | LE Controller |
| 0x207E | 8 | 126 | `7E 20` | HCI_LE_Subrate_Request | LE Controller |
| 0x207F | 8 | 127 | `7F 20` | HCI_LE_Set_Extended_Advertising_Parameters_V2 | LE Controller |
| 0x2080 | 8 | 128 | `80 20` | HCI_LE_Set_Decision_Data | LE Controller |
| 0x2081 | 8 | 129 | `81 20` | HCI_LE_Set_Decision_Instructions | LE Controller |
| 0x2082 | 8 | 130 | `82 20` | HCI_LE_Set_Periodic_Advertising_Subevent_Data | LE Controller |
| 0x2083 | 8 | 131 | `83 20` | HCI_LE_Set_Periodic_Advertising_Response_Data | LE Controller |
| 0x2084 | 8 | 132 | `84 20` | HCI_LE_Set_Periodic_Sync_Subevent | LE Controller |
| 0x2085 | 8 | 133 | `85 20` | HCI_LE_Extended_Create_Connection_V2 | LE Controller |
| 0x2086 | 8 | 134 | `86 20` | HCI_LE_Set_Periodic_Advertising_Parameters_V2 | LE Controller |
| 0x2087 | 8 | 135 | `87 20` | HCI_LE_Read_All_Local_Supported_Features | LE Controller |
| 0x2088 | 8 | 136 | `88 20` | HCI_LE_Read_All_Remote_Features | LE Controller |
| 0x2089 | 8 | 137 | `89 20` | HCI_LE_CS_Read_Local_Supported_Capabilities | LE Controller |
| 0x208A | 8 | 138 | `8A 20` | HCI_LE_CS_Read_Remote_Supported_Capabilities | LE Controller |
| 0x208B | 8 | 139 | `8B 20` | HCI_LE_CS_Write_Cached_Remote_Supported_Capabilities | LE Controller |
| 0x208C | 8 | 140 | `8C 20` | HCI_LE_CS_Security_Enable | LE Controller |
| 0x208D | 8 | 141 | `8D 20` | HCI_LE_CS_Set_Default_Settings | LE Controller |
| 0x208E | 8 | 142 | `8E 20` | HCI_LE_CS_Read_Remote_Fae_Table | LE Controller |
| 0x208F | 8 | 143 | `8F 20` | HCI_LE_CS_Write_Cached_Remote_Fae_Table | LE Controller |
| 0x2090 | 8 | 144 | `90 20` | HCI_LE_CS_Create_Config | LE Controller |
| 0x2091 | 8 | 145 | `91 20` | HCI_LE_CS_Remove_Config | LE Controller |
| 0x2092 | 8 | 146 | `92 20` | HCI_LE_CS_Set_Channel_Classification | LE Controller |
| 0x2093 | 8 | 147 | `93 20` | HCI_LE_CS_Set_Procedure_Parameters | LE Controller |
| 0x2094 | 8 | 148 | `94 20` | HCI_LE_CS_Procedure_Enable | LE Controller |
| 0x2095 | 8 | 149 | `95 20` | HCI_LE_CS_Test | LE Controller |
| 0x2096 | 8 | 150 | `96 20` | HCI_LE_CS_Test_End | LE Controller |
| 0x2097 | 8 | 151 | `97 20` | HCI_LE_Set_Host_Feature_V2 | LE Controller |
| 0x2098 | 8 | 152 | `98 20` | HCI_LE_Add_Device_To_Monitored_Advertisers_List | LE Controller |
| 0x2099 | 8 | 153 | `99 20` | HCI_LE_Remove_Device_From_Monitored_Advertisers_List | LE Controller |
| 0x209A | 8 | 154 | `9A 20` | HCI_LE_Clear_Monitored_Advertisers_List | LE Controller |
| 0x209B | 8 | 155 | `9B 20` | HCI_LE_Read_Monitored_Advertisers_List_Size | LE Controller |
| 0x209C | 8 | 156 | `9C 20` | HCI_LE_Enable_Monitoring_Advertisers | LE Controller |
| 0x209D | 8 | 157 | `9D 20` | HCI_LE_Frame_Space_Update | LE Controller |
| 0x209E | 8 | 158 | `9E 20` | HCI_LE_Set_Resolvable_Private_Address_Timeout_V2 | LE Controller |
| 0x209F | 8 | 159 | `9F 20` | HCI_LE_Enable_Utp_Ota_Mode | LE Controller |
| 0x20A0 | 8 | 160 | `A0 20` | HCI_LE_Utp_Send | LE Controller |
| 0x20A1 | 8 | 161 | `A1 20` | HCI_LE_Connection_Rate_Request | LE Controller |
| 0x20A2 | 8 | 162 | `A2 20` | HCI_LE_Set_Default_Rate_Parameters | LE Controller |
| 0x20A3 | 8 | 163 | `A3 20` | HCI_LE_Read_Minimum_Supported_Connection_Interval | LE Controller |
