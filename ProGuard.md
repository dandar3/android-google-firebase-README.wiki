### 1. Google Play Services - Basement
<pre>
# Copy "android-sdk\platforms\android-25\optional\org.apache.http.legacy.jar" to your "libs" folder
# or add this rule:
-dontwarn org.apache.http.**

# Core Protocol Buffers:
-dontwarn sun.misc.Unsafe
</pre>

### 2. Google Firebase - Messaging
<pre>
# Firebase Messaging without Firebase Analytics
-dontwarn com.google.android.gms.measurement.**
</pre>

<pre>
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement$Event
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement$Param
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement$UserProperty
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
</pre>