```tsx
/*
 * Filename: c:\PROJELER\HOOK_TEST\src\App.tsx
 * Path: c:\PROJELER\HOOK_TEST
 * Created Date: Sunday, December 27th 2026, 7:01:33 pm
 * Author: Burak
 * 
 */

import { memo, useCallback, useState } from "react";
import { View, Text, Pressable, StyleSheet, StatusBar } from "react-native";

export default function App()
{
    /*
        useCallback fonksiyonun kendisini saklar.
    */

    // Sayacı arttırmak için gereken state
    const [sayi, setSayi] = useState(0);

    // Sayi Arttırma fonksiyonunu useCallback ile sarıyoruz ve yeniden render edilmesini önlüyoruz
    // Yani yeni bir referans oluşturmuyor, olan referansı koruyor
    // () => {} şeklinde oluşturmuş olsaydık yeni bir referans oluştururdu.
    // useCallback ile sarıldığı için ilk mount olduğunda "App render" ve "ArttirButonu render" yazacak
    // daha sonra butona basıldığında sadece "App render" yazacak.
    const sayiArttir = useCallback(() =>
    {
        setSayi((p) => p + 1);
    },
    []); // bu kısım [] olduğu için fonksiyon hep aynı kalır, ama react kurallarına aykırıdır setSayi verilebilir ama verilmese de çalışır

    // Render testini doğru tespit etmek için üstteki sayiArttir fonksiyonunu devre dışı bırakıp bunu aktif edebilirsiniz
    // ilk önce "App render" yazacak sonra "ArttirButonu render" yazacak
    //
    // const sayiArttir = () => setSayi((p) => p + 1);

    console.log("App render");

    return (
        <View style={styles.container}>
            <StatusBar barStyle="dark-content" animated={true} />

            <Text style={styles.text}>Sayı: {sayi}</Text>

            {/* 
                onPress kısmına sabit bir sayiArttir referansı verildiği için
                yeniden render edilmiyor. Ayrıca "ArttirButonu" memo ile sarılması lazım
                yoksa "ArttirButonu" yine render olur
            */}
            <ArttirButonu onPress={sayiArttir} />
        </View>
    );
}

const ArttirButonu = memo(function ArttirButonu({ onPress }: { onPress: () => void })
{
    console.log("ArttirButonu render");

    return (
        <Pressable style={styles.buton} onPress={onPress}>
            <Text style={styles.butonText}>Sayıyı arttır</Text>
        </Pressable>
    );
});

const styles = StyleSheet.create(
{
    container: {
        flex: 1,
        gap: 20,
        paddingTop: 50,
    },

    text: {
        textAlign: "center",
    },

    buton: {
        backgroundColor: "black",
        padding: 10,
        alignItems: "center",
    },

    butonText: {
        color: "white",
    },
})
```
