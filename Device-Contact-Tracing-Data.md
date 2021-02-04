### **Step 1: Add this piece of code**

int i = 4;

class MyTask extends TimerTask {

    public void run() {
        if (mGattCharacteristics != null) {
            if (mGattCharacteristics.size() > 3) {
                if (i == 78) i = 4;
                BluetoothGattCharacteristic characteristic;
                characteristic =
                        mGattCharacteristics.get(6).get(i);
                i = i + 1;
                final int charaProp = characteristic.getProperties();
                if ((charaProp | BluetoothGattCharacteristic.PROPERTY_READ) > 0) {
                    if (mNotifyCharacteristic != null
                            && mBluetoothLeService != null) {
                        mBluetoothLeService.setCharacteristicNotification(
                                mNotifyCharacteristic, false);
                        mNotifyCharacteristic = null;
                    }
                    if (mBluetoothLeService != null) {
                        mBluetoothLeService.readCharacteristic(characteristic);
                    }
                }
                if ((charaProp | BluetoothGattCharacteristic.PROPERTY_NOTIFY) > 0) {
                    mNotifyCharacteristic = characteristic;
                    if (mBluetoothLeService != null) {
                        mBluetoothLeService.setCharacteristicNotification(
                                characteristic, true);
                    }
                }
            }
        }
     }
}

### **Step 2: Fetching Contact Tracing Data**

**attributes.getAlrt_wr_mac_id() & attributes.getCntct_dt()** returns Contact Tracing Data.

Add this after conn.display(intent.getStringExtra(BluetoothLeService.EXTRA_DATA));
Provides Conditions !attributes.getAlrt_wr_mac_id().matches("") && attributes.getAlrt_wr_mac_id().length() > 4.

![](https://github.com/avishekmca/T19Device/blob/main/wiki_img/img_9.PNG)

