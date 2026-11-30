Welcome to the sajiklive wiki!

package com.example.sajiklive

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

val DarkBg = Color(0xFF101018)
val Red = Color(0xFFE50936)
val CardBg = Color(0xFF20202C)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            SajikLiveApp()
        }
    }
}

@Composable
fun SajikLiveApp() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .background(DarkBg)
            .padding(16.dp)
    ) {
        // Header
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(
                "Sajik Live",
                color = Color.White,
                fontSize = 27.sp,
                fontWeight = FontWeight.Bold
            )

            Text(
                "● LIVE",
                color = Color.White,
                modifier = Modifier
                    .background(Red, RoundedCornerShape(8.dp))
                    .padding(10.dp),
                fontWeight = FontWeight.Bold
            )
        }

        Spacer(Modifier.height(25.dp))

        Text(
            "Welcome to Sajik Live",
            color = Color.White,
            fontSize = 20.sp,
            fontWeight = FontWeight.Bold
        )

        Spacer(Modifier.height(20.dp))

        // Profile
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .background(CardBg, RoundedCornerShape(15.dp))
                .padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .size(65.dp)
                    .background(Red, CircleShape),
                contentAlignment = Alignment.Center
            ) {
                Text("S", color = Color.White, fontSize = 30.sp)
            }

            Spacer(Modifier.width(15.dp))

            Column {
                Text(
                    "Sajik",
                    color = Color.White,
                    fontSize = 20.sp,
                    fontWeight = FontWeight.Bold
                )
                Text("My Profile", color = Color.LightGray)
            }
        }

        Spacer(Modifier.height(20.dp))

        // Statistics
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            StatCard("Followers", "0")
            StatCard("Fans", "0")
            StatCard("Friends", "0")
        }

        Spacer(Modifier.height(25.dp))

        Text(
            "Live Rooms",
            color = Color.White,
            fontSize = 21.sp,
            fontWeight = FontWeight.Bold
        )

        Spacer(Modifier.height(12.dp))

        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(220.dp)
                .border(2.dp, Red, RoundedCornerShape(15.dp))
                .background(CardBg, RoundedCornerShape(15.dp)),
            contentAlignment = Alignment.Center
        ) {
            Column(horizontalAlignment = Alignment.CenterHorizontally) {
                Text("🔴", fontSize = 40.sp)
                Text(
                    "No Live Stream Yet",
                    color = Color.White,
                    fontSize = 18.sp
                )
                Text(
                    "Live streaming coming soon",
                    color = Color.LightGray
                )
            }
        }

        Spacer(Modifier.weight(1f))

        // Bottom navigation design
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .background(CardBg, RoundedCornerShape(15.dp))
                .padding(vertical = 15.dp),
            horizontalArrangement = Arrangement.SpaceAround
        ) {
            NavItem("🏠", "Home")
            NavItem("🔴", "Live")
            NavItem("💬", "Chat")
            NavItem("👤", "Profile")
        }
    }
}

@Composable
fun StatCard(title: String, number: String) {
    Column(
        modifier = Modifier
            .width(105.dp)
            .background(CardBg, RoundedCornerShape(12.dp))
            .padding(12.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(number, color = Red, fontSize = 24.sp,
            fontWeight = FontWeight.Bold)
        Text(title, color = Color.White, fontSize = 13.sp)
    }
}

@Composable
fun NavItem(icon: String, title: String) {
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text(icon, fontSize = 22.sp)
        Text(title, color = Color.White, fontSize = 12.sp)
    }
}
