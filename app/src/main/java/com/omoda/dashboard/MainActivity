package com.omoda.dashboard

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.material3.darkColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.omoda.dashboard.simulator.SimulatorRepository

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val repository = remember { SimulatorRepository() }
            val state by repository.observeState().collectAsState(initial = DashboardState())

            MaterialTheme(colorScheme = darkColorScheme()) {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = Color(0xFF0E1318)
                ) {
                    DashboardScreen(state = state)
                }
            }
        }
    }
}

@Composable
fun DashboardScreen(state: DashboardState) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = "OMODA C5 EV DASHBOARD",
            color = Color(0xFF64E9CE),
            fontSize = 22.sp,
            fontWeight = FontWeight.Bold
        )

        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            MetricCard(
                title = "SPEED",
                value = "${state.speedKmh} km/h",
                modifier = Modifier.weight(1f)
            )
            MetricCard(
                title = "BATTERY",
                value = "${state.batteryPercent}%",
                modifier = Modifier.weight(1f)
            )
        }

        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            MetricCard(
                title = "EST. RANGE",
                value = "${state.rangeKm} km",
                modifier = Modifier.weight(1f)
            )
            MetricCard(
                title = "POWER",
                value = "${state.powerKw} kW",
                modifier = Modifier.weight(1f)
            )
        }

        Text(
            text = "Simulator Status: ${if (state.simulatorRunning) "Running" else "Idle"}",
            color = Color(0xFF9FB0BE),
            fontSize = 14.sp
        )
    }
}

@Composable
fun MetricCard(title: String, value: String, modifier: Modifier = Modifier) {
    Card(
        modifier = modifier,
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(containerColor = Color(0xFF18222C))
    ) {
        Column(
            modifier = Modifier
                .background(Color(0xFF18222C))
                .padding(20.dp),
            verticalArrangement = Arrangement.spacedBy(6.dp)
        ) {
            Text(text = title, color = Color(0xFF8FA3B5), fontSize = 13.sp)
            Text(text = value, color = Color.White, fontSize = 28.sp, fontWeight = FontWeight.Bold)
        }
    }
}
