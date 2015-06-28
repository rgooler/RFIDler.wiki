Cloning a hid26 tag
-------------------
Launch the RFIDler Console

    RFIDler> set tag hid26
    *HID26> uid
    00630119
    
    *HID26> copy q5
    Configuring VTAG for emulation
    OK
    
    *HID26> vtag 

         Type: Q5
    Emulating: HID26
      Raw UID: 1D555955556955A5A99A65A9
          UID: 00630119

         Data:

            0: E6018056
            1: 1D555955
            2: 556955A5
            3: A99A65A9

    *HID26> clone
    1: 1D555955
    2: 556955A5
    3: A99A65A9

    0: E6018056