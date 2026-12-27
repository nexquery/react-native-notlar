```tsx
/*
 * Filename: c:\PROJELER\HOOK_TEST\src\App.tsx
 * Path: c:\PROJELER\HOOK_TEST
 * Created Date: Sunday, December 27th 2026, 7:01:33 pm
 * Author: Burak
 * 
 */

import { memo, useState } from "react";
import { View, Text, Pressable, StyleSheet } from "react-native";
import { FlashList, ListRenderItemInfo } from "@shopify/flash-list";

// Metin Propsu
type MetinProps =
{
    id: number;
    metin: string;
}

// Metin Listesini MetinProps şeklinde array oluştur
const MetinList: MetinProps[] = [
    { id: 1, metin: "Metin 1" },
    { id: 2, metin: "Metin 2" },
    { id: 3, metin: "Metin 3" },
    { id: 4, metin: "Metin 4" },
    { id: 5, metin: "Metin 5" },
]

export default function App()
{
    // Seçim olunca render edecek state
    const [deger, setDeger] = useState(-1);

    // keyExtractor parametrelerini burada tanımlıyoruz, ama App dışında da tanımlayabiliyoriz
    const keyExtractor = (item: MetinProps, index: number) => item.id.toString();

    console.log("------------------");
    return (
        <View style={styles.container}>
            <Pressable style={styles.buton} onPress={() => setDeger(1)}>
                <Text style={{ color: 'white' }}>Seçim: 1</Text>
            </Pressable>

            <Pressable style={styles.buton} onPress={() => setDeger(2)}>
                <Text style={{ color: 'white' }}>Seçim: 2</Text>
            </Pressable>

            <Pressable style={styles.buton} onPress={() => setDeger(3)}>
                <Text style={{ color: 'white' }}>Seçim: 3</Text>
            </Pressable>

            <Pressable style={styles.buton} onPress={() => setDeger(4)}>
                <Text style={{ color: 'white' }}>Seçim: 4</Text>
            </Pressable>

            <Pressable style={styles.buton} onPress={() => setDeger(5)}>
                <Text style={{ color: 'white' }}>Seçim: 5</Text>
            </Pressable>

            <FlashList
                data={MetinList}
                renderItem={RenderItem}
                keyExtractor={keyExtractor}
                extraData={deger}
            />
        </View>
    );
}

// Render edilecek item fonksiyonu ve parametreleri
function RenderItem({ item, index, target, extraData }: ListRenderItemInfo<MetinProps>)
{
    // Satır fonksiyonu memo ile sarıp yeniden render edilmesini önlüyoruz
    // {...item} MetinProps dan gelen verileri Satir fonksiyonuna iletecek {id, metin}
    return <Satir {...item} secili={item.id === extraData} />;
}

// Memo ile sarılınca gereksiz renderları önleyecek
const Satir = memo(function Satir({ id, metin, secili }: MetinProps & { secili: boolean })
{
    console.log("Satır render: ", id);
    return (
        <View style={[styles.item, secili && styles.itemSecili]}>
            <Text>{metin}</Text>
        </View>
    );
});

const styles = StyleSheet.create(
{
    container: {
        flex: 1,
        gap: 20,
        paddingTop: 50,
    },

    buton: {
        backgroundColor: 'black',
        padding: 10,
        alignItems: "center",
    },

    item: {
        backgroundColor: 'pink',
        marginBottom: 10,
        padding: 10,
    },

    itemSecili: {
        backgroundColor: 'yellow',
    }
})
```
