package com.omoda.dashboard.simulator

import com.omoda.dashboard.DashboardState
import com.omoda.dashboard.DataSource
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow
import kotlin.math.round
import kotlin.math.sin

class SimulatorRepository : DataSource {
    override fun observeState(): Flow<DashboardState> = flow {
        var tick = 0
        var battery = 82
        while (true) {
            val wave = sin(tick * 0.25)
            val speed = ((wave + 1.0) * 45.0).toInt().coerceIn(0, 95)
            val power = if (speed > 20) (speed * 0.42) else -4.5
            if (tick % 15 == 0 && battery > 15) {
                battery -= 1
            }
            val estRange = (battery * 4.5).toInt()

            emit(
                DashboardState(
                    speedKmh = speed,
                    batteryPercent = battery,
                    rangeKm = estRange,
                    powerKw = round(power * 10.0) / 10.0,
                    simulatorRunning = true
                )
            )
            tick++
            delay(1000L)
        }
    }
}
