======================
Firmware-Konfiguration
======================

Um eine ESPHome-Firmware zu erstellen, muss eine YAML-basierte Konfigurationsdatei erstellt werden. Du kannst die in diesem Repository bereitgestellte `Beispielkonfigurationsdatei <https://github.com/jensrossbach/esphome-luxtronik-v1/blob/main/example_config/luxtronik_lwc.yaml>`_ als Ausgangspunkt verwenden und sie an deine Bedürfnisse anpassen.

Prinzipiell gibt es zwei Möglichkeiten, die ESPHome-Firmware zu bauen:

#. `Über Home Assistant mit dem ESPHome Device Compiler Add-on <https://www.esphome.io/guides/getting_started_hassio>`_
#. `Über die Kommandozeile mit dem ESPHome Python-Paket <https://www.esphome.io/guides/getting_started_command_line>`_

Für welche Methode du dich entscheiden solltest, hängt davon ab, wie vertraut du mit ESPHome bist und ob du lieber mit einer grafischen Benutzeroberfläche oder mit der Kommandozeile arbeitest. Außerdem könnte die Leistungsfähigkeit des Hosts, auf dem du die Firmware baust, eine Rolle spielen, um den Vorgang zu beschleunigen.

.. note::

    Es ist **nicht** nötig, dieses Repository zu kopieren ("forken") und die Anpassungen an der Beispielkonfiguration im kopierten Repository vorzunehmen. Stattdessen reicht es aus, die Beispielkonfiguration lokal zu speichern und anzupassen oder die angepasste Konfiguration auf deinem Home Assistant Host abzulegen (sollte die Erstellung der ESPHome-Firmware mithilfe des ESPHome Device Compiler Add-ons erwünscht sein).

Die folgenden Abschnitte beschreiben die wichtigsten Komponenten, die in der Firmware-Konfigurationsdatei enthalten sind.

.. _luxtronik-component:

Luxtronik-Komponente
====================

Die Luxtronik-Komponente (``luxtronik_v1``) ist das Fundament der Luxtronik-Plattform und muss hinzugefügt werden, um die Luxtronik-Sensoren, -Aktoren und -Aktionen zu verwenden.

Da es sich um eine benutzerdefinierte Komponente handelt, die nicht Teil von ESPHome ist, muss sie explizit importiert werden. Am einfachsten ist es, die Komponente direkt aus diesem Repository zu laden.

.. rubric:: Beispiel

.. code-block:: yaml

    external_components:
      - source: github://jensrossbach/esphome-luxtronik-v1
        components: [luxtronik_v1]

.. hint::

    Im obigen Beispiel wird der neueste Stand der Komponente aus dem ``main`` Branch des Repositories geladen. Ich empfehle aber, mittels Versionsnummer auf einen freigegebenen Stand zu verweisen, um mehr Kontrolle darüber zu haben, welcher Software-Stand verwendet wird und um besser auf "breaking changes" reagieren zu können. Siehe Beispielkonfiguration, wie das gemacht werden kann.


Die folgenden allgemeinen Einstellungen können konfiguriert werden:

.. list-table::
    :header-rows: 1

    * - Option
      - Typ
      - Benötigt
      - Bereich
      - Standard
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - nein
      - \-
      - \-
      - Instanz der Luxtronik-Komponente
    * - ``uart_id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - ja
      - \-
      - \-
      - Konfigurierte :ref:`UART-Komponente <uart-component>` zum Abrufen der Daten von der Luxtronik Heizungssteuerung
    * - ``update_interval``
      - Zahl
      - nein
      - Positive Zeitdauer
      - 60s
      - Das Intervall, in dem die Komponente Daten vom Heizungssteuergerät abruft
    * - ``request_delay``
      - Zahl
      - nein
      - 0 bis 2000
      - 0
      - Verzögerung in Millisekunden zwischen einzelnen Datensatz-Anfragen
    * - ``response_timeout``
      - Zahl
      - nein
      - 500 bis 5000
      - 2000
      - Maximale Zeit in Millisekunden, die nach einer Datensatz-Anfrage auf die Antwort gewartet wird, bevor ein Wiederholungsversuch gestartet wird
    * - ``max_retries``
      - Zahl
      - nein
      - 0 bis 15
      - 5
      - Maximale Anzahl an Wiederholungsversuchen, bevor mit der nächsten Datensatz-Anfrage fortgefahren wird
    * - ``include_datasets``
      - Zahlenliste
      - nein
      - 1100, 1200, 1300, 1450, 1500, 1600, 1700, 3200, 3400, 3405, 3505
      - Alle
      - Datensätze, die angefragt werden sollen [#fn1]_

.. [#fn1] Es sollte sicher gestellt sein, dass keine Sensoren von ausgelassenen Datensätzen konfiguriert sind, da diese anderenfalls keine Werte erhalten werden. Siehe Abschnitt `Sensoren <https://github.com/jensrossbach/esphome-luxtronik-v1#sensoren>`_ um mehr darüber zu erfahren, welche Sensoren in welchen Datensätzen enthalten sind.

.. rubric:: Beispiel

.. code-block:: yaml

    luxtronik_v1:
      uart_id: uart_bus
      update_interval: 300s   # Aktualisierung alle 5 Minuten
      request_delay: 100      # Verzögerung von 100 Millisekunden zwischen den Anfragen
      response_timeout: 3000  # Maximal 3 Sekunden, bis Antwort kommen muss
      max_retries: 10         # Maximal 10 Wiederholungsversuche
      include_datasets:       # Alle Datensätze außer Fehler und Abschaltungen
          - 1100
          - 1200
          - 1300
          - 1450
          - 1700
          - 3200
          - 3400
          - 3405
          - 3505

.. _uart-component:

UART-Komponente
===============

Eine `UART-Komponente <https://www.esphome.io/components/uart.html>`_ ist für die korrekte Funktion der Luxtronik-Plattform zwingend erforderlich und muss daher immer hinzugefügt werden. Die seriellen Kommunikationsparameter (Baudrate, Datenbits, Stopbits und Parität) sind durch die Luxtronik V1 Heizungssteuerung fest vorgegeben und dürfen daher nicht verändert werden. Lediglich die RX- und TX-Pins können in Abhängigkeit von der verwendeten Hardware angepasst werden.

+-----------+--------------+
| Parameter | Wert         |
+===========+==============+
| Baudrate  | 57600 Bits/s |
+-----------+--------------+
| Datenbits | 8            |
+-----------+--------------+
| Stopbits  | 1            |
+-----------+--------------+
| Parität   | Keine        |
+-----------+--------------+

.. rubric:: Beispiel

Nachfolgend ein Beispiel für ein ESP32 NodeMCU, das den UART2 verwendet:

.. code-block:: yaml

    uart:
      id: uart_bus
      rx_pin: GPIO16    # UART2 RX
      tx_pin: GPIO17    # UART2 TX
      baud_rate: 57600
      data_bits: 8
      stop_bits: 1
      parity: NONE

Time-Komponente
===============

Eine `Time-Komponente <https://www.esphome.io/components/time>`_ ist nicht unbedingt erforderlich, wird aber empfohlen, wenn du die Fehler- und Abschaltungssensoren verwenden möchtest. Diese Sensoren liefern Zeitstempel und die Time-Komponente stellt sicher, dass die Zeitstempel der Luxtronik Heizungssteuerung anhand der richtigen Zeitzone interpretiert werden.

.. rubric:: Beispiel

Nachfolgend ein Beispiel, das Home Assistant als Zeitquelle verwendet:

.. code-block:: yaml

    time:
      - platform: homeassistant
        id: ha_time

API/MQTT-Komponente
===================

Eine `API-Komponente <https://www.esphome.io/components/api.html>`_ ist erforderlich, wenn der ESP in Home Assistant integriert werden soll. Für den Fall, dass eine alternative Hausautomatisierungs-Software verwendet werden soll, muss stattdessen eine `MQTT-Komponente <https://www.esphome.io/components/mqtt.html>`_ hinzugefügt werden. Allerdings funktionieren dann bestimmte Mechanismen wie das Überschreiben des Zählerstands oder das Wiederherstellen des letzten Zählerstands nach einem Neustart (siehe weiter unten für Details) u.U. nicht mehr.

.. rubric:: Beispiel

Nachfolgend ein Beispiel für die Integration mit Home Assistant (und verschlüsselter API):

.. code-block:: yaml

    api:
      encryption:
        key: !secret ha_api_key

Und hier ein Beispiel für die Verwendung mit einer alternativen Hausautomatisierungs-Software mittels MQTT:

.. code-block:: yaml

    mqtt:
      broker: 10.0.0.2
      username: !secret mqtt_user
      password: !secret mqtt_password

WiFi-Komponente
===============

Eine `WiFi-Komponente <https://www.esphome.io/components/wifi.html>`_ sollte vorhanden sein, da die Sensor-Werte ansonsten nicht ohne weiteres an ein anderes Gerät übertragen werden können.

.. rubric:: Beispiel

.. code-block:: yaml

    wifi:
      ssid: !secret wifi_ssid
      password: !secret wifi_password

Sensoren
========

Die Luxtronik-Plattform stellt verschiedene Sensoren zur Verfügung, welche Daten von der Heizungssteuerung ausgeben. Alle Sensoren sind optional und können weggelassen werden, wenn sie nicht benötigt werden. Je nach Art der von der Luxtronik-Heizungssteuerung gelieferten Daten werden entweder numerische, binäre oder Textsensoren verwendet, um die Werte auszugeben.

Numerische Sensoren
-------------------

Die folgenden numerischen Sensoren können konfiguriert werden:

+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| Sensor                               | Geräteklasse    | Einheit | Datensatz | Beschreibung                                                                 |
+======================================+=================+=========+===========+==============================================================================+
| ``flow_temperature``                 | ``temperature`` | °C      | 1100      | Ist-Temperatur Vorlauf Heizkreis                                             |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``return_temperature``               | ``temperature`` | °C      | 1100      | Ist-Temperatur Rücklauf Heizkreis                                            |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``return_set_temperature``           | ``temperature`` | °C      | 1100      | Soll-Temperatur Rücklauf Heizkreis                                           |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``hot_gas_temperature``              | ``temperature`` | °C      | 1100      | Temperatur Heißgas                                                           |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``outside_temperature``              | ``temperature`` | °C      | 1100      | Außentemperatur                                                              |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``hot_water_temperature``            | ``temperature`` | °C      | 1100      | Ist-Temperatur Brauchwarmwasser                                              |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``hot_water_set_temperature``        | ``temperature`` | °C      | 1100      | Soll-Temperatur Brauchwarmwasser                                             |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heat_source_input_temperature``    | ``temperature`` | °C      | 1100      | Temperatur Wärmequelleneintritt                                              |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heat_source_output_temperature``   | ``temperature`` | °C      | 1100      | Temperatur Wärmequellenaustritt                                              |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``mixed_circuit_1_temperature``      | ``temperature`` | °C      | 1100      | Ist-Temperatur Vorlauf Mischkreis 1                                          |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``mixed_circuit_1_set_temperature``  | ``temperature`` | °C      | 1100      | Soll-Temperatur Vorlauf Mischkreis 1                                         |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``remote_adjuster_temperature``      | ``temperature`` | °C      | 1100      | Temperatur Raumfernversteller                                                |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_hc_return_offset``   | ``temperature`` | °C      | 3400      | Abweichung der Rücklauf-Temperatur zu der Temperatur der Heizkreis-Heizkurve |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_hc_endpoint``        | ``temperature`` | °C      | 3400      | Endpunkt der Heizkreis-Heizkurve                                             |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_hc_parallel_shift``  | ``temperature`` | °C      | 3400      | Parallelverschiebung der Heizkreis-Heizkurve                                 |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_hc_night_setback``   | ``temperature`` | °C      | 3400      | Nachtabsenkung der Heizkreis-Heizkurve                                       |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_hc_constant_return`` | ``temperature`` | °C      | 3400      | Festwert für den Rücklauf des Heizkreises                                    |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_mc1_endpoint``       | ``temperature`` |  °C     |3400       | Endpunkt der Mischkreis-1-Heizkurve                                          |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_mc1_parallel_shift`` | ``temperature`` | °C      | 3400      | Parallelverschiebung der Mischkreis-1-Heizkurve                              |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_mc1_night_setback``  | ``temperature`` | °C      | 3400      | Nachtabsenkung der Mischkreis-1-Heizkurve                                    |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``heating_curve_mc1_constant_flow``  | ``temperature`` | °C      | 3400      | Festwert für den Vorlauf des Mischkreises 1                                  |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``impulses_compressor_1``            | \-              | \-      | 1450      | Impulse Verdichter 1                                                         |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+
| ``impulses_compressor_2``            | \-              | \-      | 1450      | Impulse Verdichter 2                                                         |
+--------------------------------------+-----------------+---------+-----------+------------------------------------------------------------------------------+

Detaillierte Informationen zu den Konfigurationsmöglichkeiten der einzelnen Elemente findest du in der Dokumentation der `ESPHome Sensorkomponenten <https://www.esphome.io/components/sensor>`_.

.. rubric:: Beispiel

.. code-block:: yaml

    sensor:
      - platform: luxtronik_v1
        flow_temperature:
          name: Ist-Temperatur Vorlauf Heizkreis
        return_temperature:
          name: Ist-Temperatur Rücklauf Heizkreis
        return_set_temperature:
          name: Soll-Temperatur Rücklauf Heizkreis

.. _diagnostic-sensors:

Binäre Sensoren
---------------

Die folgenden binären Sensoren können konfiguriert werden:

+--------------------------------+--------------+-----------+-------------------------------------------+
| Sensor                         | Geräteklasse | Datensatz | Beschreibung                              |
+================================+==============+===========+===========================================+
| ``defrost_brine_flow``         | \-           | 1200      | Abtau, Soledruck, Durchfluss              |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``power_provider_lock_period`` | ``lock``     | 1200      | Sperrzeit EVU                             |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``low_pressure_state``         | ``problem``  | 1200      | Niederdruckpressostat                     |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``high_pressure_state``        | ``problem``  | 1200      | Hodruckpressostat                         |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``engine_protection``          | ``problem``  | 1200      | Motorschutz                               |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``external_power``             | \-           | 1200      | Fremdstromanode                           |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``defrost_valve``              | \-           | 1300      | Abtauventil                               |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``hot_water_pump``             | ``running``  | 1300      | Brauchwarmwasserumwälzpumpe               |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``heating_pump``               | ``running``  | 1300      | Heizungsumwälzpumpe                       |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``floor_heating_pump``         | ``running``  | 1300      | Fußbodenheizungsumwälzpumpe               |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``housing_ventilation``        | ``running``  | 1300      | Ventilation Wärmepumpengehäuse            |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``ventilation_pump``           | ``running``  | 1300      | Ventilator, Brunnen- oder Soleumwälzpumpe |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``compressor_1``               | ``running``  | 1300      | Verdichter 1 in Wärmepumpe                |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``compressor_2``               | ``running``  | 1300      | Verdichter 2 in Wärmepumpe                |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``extra_pump``                 | ``running``  | 1300      | Zusatzumwälzpumpe - Zirkulationspumpe     |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``secondary_heater_1``         | ``running``  | 1300      | Zweiter Wärmeerzeuger 1                   |
+--------------------------------+--------------+-----------+-------------------------------------------+
| ``secondary_heater_2_failure`` | ``problem``  | 1300      | Zweiter Wärmeerzeuger 2 - Sammelstörung   |
+--------------------------------+--------------+-----------+-------------------------------------------+

Desweiteren kann folgender diagnostischer Binärsensor konfiguriert werden:

+--------------------------+--------------+-------------------------------------------------------------------------+
| Sensor                   | Geräteklasse | Beschreibung                                                            |
+==========================+==============+=========================================================================+
| ``device_communication`` | ``problem``  | Zeigt an, ob die Kommunikation mit dem Heizungssteuergerät funktioniert |
+--------------------------+--------------+-------------------------------------------------------------------------+

Detaillierte Informationen zu den Konfigurationsmöglichkeiten der einzelnen Elemente findest du in der Dokumentation der `ESPHome Binärsensorkomponenten <https://www.esphome.io/components/binary_sensor>`_ und der `ESPHome Sensorkomponenten <https://www.esphome.io/components/sensor>`_.

.. rubric:: Beispiel

.. code-block:: yaml

    binary_sensor:
      - platform: luxtronik_v1
        hot_water_pump:
          name: Brauchwarmwasserumwälzpumpe
        floor_heating_pump:
          name: Fußbodenheizungsumwälzpumpe
        ventilation_pump:
          name: Ventilator
        compressor_1:
          name: Verdichter
        power_provider_lock_period:
          name: Sperrzeit EVU
        device_communication:
          name: Gerätekommunikation

Textsensoren
------------

Die folgenden Textsensoren können konfiguriert werden:

+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| Sensor                                  | Geräteklasse  | Datensatz | Beschreibung                                             |
+=========================================+===============+===========+==========================================================+
| ``device_type``                         | \-            | 1700      | Wärmepumpentyp                                           |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``firmware_version``                    | \-            | 1700      | Software-Stand Firmware                                  |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``bivalence_level``                     | \-            | 1700      | Bivalenzstufe                                            |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``operational_state``                   | \-            | 1700      | Betriebszustand                                          |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``heating_mode``                        | \-            | 3405      | Betriebsart Heizung                                      |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``hot_water_mode``                      | \-            | 3505      | Betriebsart Brauchwarmwasser                             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``mixer_1_state``                       | \-            | 1300      | Zustand Mischer 1                                        |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``operating_hours_compressor_1``        | \-            | 1450      | Betriebsstunden Verdichter 1                             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``average_operating_time_compressor_1`` | \-            | 1450      | Durchschnittliche Laufzeit Verdichter 1                  |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``operating_hours_compressor_2``        | \-            | 1450      | Betriebsstunden Verdichter 2                             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``average_operating_time_compressor_2`` | \-            | 1450      | Durchschnittliche Laufzeit Verdichter 2                  |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``operating_hours_secondary_heater_1``  | \-            | 1450      | Betriebsstunden Zweiter Wärmeerzeuger 1                  |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``operating_hours_secondary_heater_2``  | \-            | 1450      | Betriebsstunden Zweiter Wärmeerzeuger 2                  |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``operating_hours_heat_pump``           | \-            | 1450      | Betriebsstunden Wärmepumpe                               |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_1_code``                        | \-            | 1500      | Fehler-Code #1 im Fehlerspreicher (ältester)             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_1_time``                        | ``timestamp`` | 1500      | Fehlerzeitpunkt #1 im Fehlerspeicher (ältester)          |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_2_code``                        | \-            | 1500      | Fehler-Code #2 im Fehlerspreicher                        |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_2_time``                        | ``timestamp`` | 1500      | Fehlerzeitpunkt #2 im Fehlerspeicher                     |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_3_code``                        | \-            | 1500      | Fehler-Code #3 im Fehlerspreicher                        |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_3_time``                        | ``timestamp`` | 1500      | Fehlerzeitpunkt #3 im Fehlerspeicher                     |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_4_code``                        | \-            | 1500      | Fehler-Code #4 im Fehlerspreicher                        |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_4_time``                        | ``timestamp`` | 1500      | Fehlerzeitpunkt #4 im Fehlerspeicher                     |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_5_code``                        | \-            | 1500      | Fehler-Code #5 im Fehlerspreicher (neuester)             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``error_5_time``                        | ``timestamp`` | 1500      | Fehlerzeitpunkt #5 im Fehlerspeicher (neuester)          |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_1_code``                 | \-            | 1600      | Abschalt-Code #1 im Abschaltungsspeicher (ältester)      |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_1_time``                 | ``timestamp`` | 1600      | Abschaltzeitpunkt #1 im Abschaltungsspeicher (ältester)  |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_2_code``                 | \-            | 1600      | Abschalt-Code #2 im Abschaltungsspeicher                 |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_2_time``                 | ``timestamp`` | 1600      | Abschaltzeitpunkt #2 im Abschaltungsspeicher             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_3_code``                 | \-            | 1600      | Abschalt-Code #3 im Abschaltungsspeicher                 |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_3_time``                 | ``timestamp`` | 1600      | Abschaltzeitpunkt #3 im Abschaltungsspeicher             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_4_code``                 | \-            | 1600      | Abschalt-Code #4 im Abschaltungsspeicher                 |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_4_time``                 | ``timestamp`` | 1600      | Abschaltzeitpunkt #4 im Abschaltungsspeicher             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_5_code``                 | \-            | 1600      | Abschalt-Code #5 im Abschaltungsspeicher  (neuester)     |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``deactivation_5_time``                 | ``timestamp`` | 1600      | Abschaltzeitpunkt #5 im Abschaltungsspeicher  (neuester) |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``hot_water_off_time_week_start_1``     | \-            | 3200      | Tägliche Sperrzeit Brauchwarmwasser 1 Beginn             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``hot_water_off_time_week_end_1``       | \-            | 3200      | Tägliche Sperrzeit Brauchwarmwasser 1 Ende               |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``hot_water_off_time_week_start_2``     | \-            | 3200      | Tägliche Sperrzeit Brauchwarmwasser 2 Beginn             |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+
| ``hot_water_off_time_week_end_2``       | \-            | 3200      | Tägliche Sperrzeit Brauchwarmwasser 2 Ende               |
+-----------------------------------------+---------------+-----------+----------------------------------------------------------+

Detaillierte Informationen zu den Konfigurationsmöglichkeiten der einzelnen Elemente findest du in der Dokumentation der `ESPHome Textsensorkomponenten <https://www.esphome.io/components/text_sensor>`_.

.. note::

    Alle Sensoren mit Zeitstempeln enthalten die Zeit als ISO-8601-Zeichenkette in koordinierter Weltzeit (UTC).

Einige der Textsensoren liefern einen festen Satz an vordefinierten Werten. Diese Werte können mit einem `Lookup-Filter <https://www.esphome.io/components/text_sensor/#map>`_ in übersetzten Text umgewandelt werden. Die möglichen Werte werden im Folgenden beschrieben.

Der Sensor ``device_type`` bietet die folgenden Werte:

+---------+-------------------------------------------+
| Wert    | Beschreibung                              |
+=========+===========================================+
| ``ERC`` | Nicht belegt                              |
+---------+-------------------------------------------+
| ``SW1`` | Sole/Wasser 1 Verdichter                  |
+---------+-------------------------------------------+
| ``SW2`` | Sole/Wasser 2 Verdichter                  |
+---------+-------------------------------------------+
| ``WW1`` | Wasser/Wasser 1 Verdichter                |
+---------+-------------------------------------------+
| ``WW2`` | Wasser/Wasser 2 Verdichter                |
+---------+-------------------------------------------+
| ``L1I`` | Luft/Wasser 1 Verdichter Innenaufstellung |
+---------+-------------------------------------------+
| ``L2I`` | Luft/Wasser 2 Verdichter Innenaufstellung |
+---------+-------------------------------------------+
| ``L1A`` | Luft/Wasser 1 Verdichter Außenaufstellung |
+---------+-------------------------------------------+
| ``L2A`` | Luft/Wasser 2 Verdichter Außenaufstellung |
+---------+-------------------------------------------+
| ``KSW`` | Kompaktheizzentrale Sole/Wasser           |
+---------+-------------------------------------------+
| ``KLW`` | Kompaktheizzentrale Luft/Wasser           |
+---------+-------------------------------------------+
| ``SWC`` | Sole/Wasser Compact                       |
+---------+-------------------------------------------+
| ``LWC`` | Luft/Wasser Compact                       |
+---------+-------------------------------------------+
| ``L2G`` | Luft/Wasser Großgerät 2 Verdichter        |
+---------+-------------------------------------------+
| ``WZS`` | Wärmezentrale Sole/Wasser                 |
+---------+-------------------------------------------+

Der Sensor ``bivalence_level`` bietet die folgenden Werte:

+-----------------------+-------------------------------------------+
| Wert                  | Beschreibung                              |
+=======================+===========================================+
| ``single_compressor`` | Ein Verdichter darf laufen                |
+-----------------------+-------------------------------------------+
| ``dual_compressor``   | Zwei Verdichter dürfen laufen             |
+-----------------------+-------------------------------------------+
| ``additional_heater`` | Zusätzlicher Wärmeerzeuger darf mitlaufen |
+-----------------------+-------------------------------------------+

Der Sensor ``operational_state`` bietet die folgenden Werte:

+-------------------+-----------------------+
| Wert              | Beschreibung          |
+===================+=======================+
| ``standby``       | Bereitschaft          |
+-------------------+-----------------------+
| ``heat``          | Heizen                |
+-------------------+-----------------------+
| ``hot_water``     | Warmwasserzubereitung |
+-------------------+-----------------------+
| ``defrost``       | Abtauen               |
+-------------------+-----------------------+
| ``swimming_pool`` | Schwimmbad            |
+-------------------+-----------------------+
| ``provider_lock`` | EVU-Sperre            |
+-------------------+-----------------------+

Die Sensoren ``heating_mode`` und ``hot_water_mode`` bieten die folgenden Werte:

+-------------------+-----------------------+
| Wert              | Beschreibung          |
+===================+=======================+
| ``auto``          | Automatik             |
+-------------------+-----------------------+
| ``second_heater`` | Zweiter Wärmeerzeuger |
+-------------------+-----------------------+
| ``party``         | Party                 |
+-------------------+-----------------------+
| ``vacation``      | Ferien                |
+-------------------+-----------------------+
| ``off``           | Aus                   |
+-------------------+-----------------------+

Die Sensoren

- ``operating_hours_compressor_1``
- ``average_operating_time_compressor_1``
- ``operating_hours_compressor_2``
- ``average_operating_time_compressor_2``
- ``operating_hours_secondary_heater_1``
- ``operating_hours_secondary_heater_2``
- ``operating_hours_heat_pump``

unterstützen das zusätzliche Konfigurationselement ``duration_format``, mit dem angegeben werden kann, wie die Zeitspanne im Sensor formatiert wird. Das Konfigurationselement kann folgende Werte annehmen:

+--------------------+--------------------------------------------------------------------------------------------------------------------------------+
| Wert               | Beschreibung                                                                                                                   |
+====================+================================================================================================================================+
| ``iso_8601``       | Die Zeitspanne wird als Zeichenkette mit einer Dauer nach ISO-8601 formatiert                                                  |
+--------------------+--------------------------------------------------------------------------------------------------------------------------------+
| ``human_readable`` | Die Zeitspanne wird als visuell lesbare Zeichenkette mit durch Doppelpunkte getrennte Stunden, Minuten und Sekunden formatiert |
+--------------------+--------------------------------------------------------------------------------------------------------------------------------+

Wenn das Konfigurationselement weggelassen wird, wird der Wert ``human_readable`` verwendet.

.. rubric:: Beispiel

.. code-block:: yaml

    text_sensor:
      - platform: luxtronik_v1
        device_type:
          name: Anlagentyp
          filters:
            map:
              - LWC -> Luft/Wasser Compact
        firmware_version:
          name: Firmware-Version
        bivalence_level:
          name: Bivalenzstufe
          filters:
            map:
              - single_compressor -> Ein Verdichter darf laufen
              - dual_compressor -> Zwei Verdichter dürfen laufen
              - additional_heater -> Zusätzlicher Wärmeerzeuger darf mitlaufen
        operational_state:
          name: Betriebszustand
          filters:
            map:
              - standby -> Bereitschaft
              - heat -> Heizen
              - hot_water -> Warmwasserzubereitung
              - defrost -> Abtauen
              - swimming_pool -> Schwimmbad
              - provider_lock -> EVU-Sperre
        operating_hours_compressor_1:
          name: Betriebsstunden Verdichter
          duration_format: iso_8601
        average_operating_time_compressor_1:
          name: Durchschnittliche Laufzeit Verdichter
          duration_format: iso_8601
        error_5_code:
          name: Letzter Fehler - Code
        error_5_time:
          name: Letzter Fehler - Zeit
        deactivation_5_code:
          name: Letzte Abschaltung - Code
        deactivation_5_time:
          name: Letzte Abschaltung - Zeit

Aktoren
=======

Die Luxtronik-Plattform stellt Aktoren zur Verfügung, die für die Eingabe von Daten zur Programmierung der Luxtronik Heizungssteuerung dienen.

Zahlen-Komponente
-----------------

Die Luxtronik Zahlen-Komponente nimmt Benutzereingaben entgegen, kann ihren internen Wert aber auch von einem Sensor der Luxtronik Heizungssteuerung übernehmen. Zudem kann ein Schalter für einen Editiermodus konfiguriert werden, um ein Überschreiben des Wertes bei einer Sensoraktualisierung zu vermeiden, solange man noch die Eingaben verändert, ohne diese an die Luxtronik Heizungssteuerung geschickt zu haben.

Zusätzlich zu allen Eigenschaften der `Zahlen-Komponente <https://www.esphome.io/components/number>`_ können noch folgende Einstellungen konfiguriert werden.

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Benötigt
      - Bereich
      - Standard
      - Beschreibung
    * - ``min_value``
      - Zahl
      - ja
      - unbegrenzt
      - \-
      - Kleinstmöglicher Eingabewert
    * - ``max_value``
      - Zahl
      - ja
      - unbegrenzt
      - \-
      - Größtmöglicher Eingabewert
    * - ``step``
      - Zahl
      - ja
      - >= 0.0
      - 0.5
      - Schrittweite für den Eingabewert
    * - ``set_action``
      - `Aktion <https://www.esphome.io/automations/actions#actions>`_
      - nein
      - \-
      - \-
      - Aktionen, die ausgeführt werden sollen, wenn der Wert von der Benutzeroberfläche aus geändert wird (der neue Wert steht Lambda-Funktionen in der Variable ``x`` zur Verfügung)
    * - ``data_source``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - nein
      - \-
      - \-
      - ID eines `Sensors <https://www.esphome.io/components/sensor>`_, der den Luxtronik-seitigen Wert zur Verfügung stellt
    * - ``edit_mode_switch``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - nein
      - \-
      - \-
      - ID eines `Schalters <https://www.esphome.io/components/switch>`_, der den Editiermodus steuert

Die Luxtronik Zahlen-Komponente ist standardmäßig der Entitätenkategorie ``config`` zugeordnet und besitzt die Geräteklasse ``temperature`` sowie die Einheit ``°C``. Diese Standardeigenschaften können bei Bedarf überschrieben werden.

.. rubric:: Beispiel

.. code-block:: yaml

    number:
      - platform: luxtronik_v1
        name: Soll-Temperatur Brauchwarmwasser
        icon: mdi:coolant-temperature
        mode: slider
        min_value: 30.0
        max_value: 65.0
        data_source: current_hot_water_set_temperature
        set_action:
          - luxtronik_v1.set_hot_water_set_temperature:
              id: luxtronik_heat_pump
              value: !lambda "return x;"

Auswahl-Komponente
------------------

Die Luxtronik Auswahl-Komponente kann einerseits über die Benutzeroberfläche gesteuert werden, andererseits die aktuelle Auswahl aber auch von einem Sensor der Luxtronik Heizungssteuerung übernehmen.

Zusätzlich zu allen Eigenschaften der `Auswahl-Komponente <https://www.esphome.io/components/select>`_ können noch folgende Einstellungen konfiguriert werden.

.. list-table::
   :header-rows: 1

   * - Parameter
     - Typ
     - Benötigt
     - Bereich
     - Standard
     - Beschreibung
   * - ``options``
     - Liste
     - ja
     - \-
     - \-
     - Liste der Auswahlmöglichkeiten
   * - ``set_action``
     - `Aktion <https://www.esphome.io/automations/actions#actions>`_
     - nein
     - \-
     - \-
     - Aktionen, die ausgeführt werden sollen, wenn die Auswahl von der Benutzeroberfläche aus geändert wird (Lambda-Funktionen steht der Name der neuen Auswahl in der Variable ``x`` und der Index der neuen Auswahl in der Variable ``i`` zur Verfügung)
   * - ``data_source``
     - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
     - nein
     - \-
     - \-
     - ID eines `Text-Sensors <https://www.esphome.io/components/text_sensor>`_, der die Luxtronik-seitige Auswahl zur Verfügung stellt

Die Luxtronik Auswahl-Komponente ist standardmäßig der Entitätenkategorie ``config`` zugeordnet. Diese Standardeigenschaft kann bei Bedarf überschrieben werden.

.. rubric:: Beispiel

.. code-block:: yaml

    select:
      - platform: luxtronik_v1
        id: target_heating_mode
        name: Betriebsart Heizung
        icon: mdi:radiator
        options:
          - Automatik
          - Zweiter Wärmeerzeuger
          - Party
          - Ferien
          - Aus
        data_source: current_heating_mode
        set_action:
          - luxtronik_v1.set_heating_mode:
              id: luxtronik_heat_pump
              mode: !lambda "return i;"

Zeitauswahl-Komponente
----------------------

Die Luxtronik Zeitauswahl-Komponente nimmt Benutzereingaben entgegen, kann ihren internen Wert aber auch von einem Sensor der Luxtronik Heizungssteuerung übernehmen. Zudem kann ein Schalter für einen Editiermodus konfiguriert werden, um ein Überschreiben des Wertes bei einer Sensoraktualisierung zu vermeiden, solange man noch die Eingaben verändert, ohne diese an die Luxtronik Heizungssteuerung geschickt zu haben.

Zusätzlich zu allen Eigenschaften der `Datums-/Zeitauswahl-Komponente <https://www.esphome.io/components/datetime>`_ können noch folgende Einstellungen konfiguriert werden.

.. list-table::
   :header-rows: 1

   * - Parameter
     - Typ
     - Benötigt
     - Bereich
     - Standard
     - Beschreibung
   * - ``set_action``
     - `Aktion <https://www.esphome.io/automations/actions#actions>`_
     - nein
     - \-
     - \-
     - Aktionen, die ausgeführt werden sollen, wenn der Wert von der Benutzeroberfläche aus geändert wird (der neue Wert steht Lambda-Funktionen in der Variable ``x`` zur Verfügung)
   * - ``data_source``
     - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
     - nein
     - \-
     - \-
     - ID eines `Text Sensors <https://www.esphome.io/components/text_sensor>`_, der den Luxtronik-seitigen Wert zur Verfügung stellt
   * - ``edit_mode_switch``
     - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
     - nein
     - \-
     - \-
     - ID eines `Schalters <https://www.esphome.io/components/switch>`_, der den Editiermodus steuert

Die Luxtronik Zeitauswahl-Komponente ist standardmäßig der Entitätenkategorie ``config`` zugeordnet. Diese Standardeigenschaft kann bei Bedarf überschrieben werden.

.. rubric:: Beispiel

.. code-block:: yaml

    datetime:
      - platform: luxtronik_v1
        id: target_hot_water_off_time_week_start_1
        name: Tägliche Sperrzeit Brauchwarmwasser 1 Beginn
        data_source: current_hot_water_off_time_week_start_1
        edit_mode_switch: hot_water_off_times_week_edit_mode

Klima-Komponente
----------------

Die Luxtronik Klima-Komponente kann zur Steuerung der Brauchwarmwasserzubereitung verwendet werden und ermöglicht es, die Brauchwarmwasserzubereitung über eine Thermostat-ähnliche Benutzeroberfläche zu bedienen.

Alle Eigenschaften der `Klima-Komponente <https://esphome.io/components/climate>`_ können konfiguriert werden, lediglich die Wertebereiche für ``visual.min_temperature`` und ``visual.max_temperature`` sind auf die Bereiche 30.0 bis 50.0 und 45.0 bis 65.0 eingeschränkt.

.. hint::

    Die Luxtronik Klima-Komponente verwendet die Sensoren ``hot_water_temperature``, ``hot_water_set_temperature``, ``hot_water_mode`` und ``operational_state``. Um eine reibungslose Funktion der Komponente zu ermöglichen, müssen daher die genannten Sensoren konfiguriert sein. Solltest du einzelne dieser Sensoren in deiner Hausautomatisierungs-Software nicht benötigen, deklariere sie in diesem Fall als "intern" statt sie aus der Konfiguration zu löschen (siehe Konfigurationsvariable ``internal`` in der Dokumentation der `ESPHome Sensorkomponenten <https://www.esphome.io/components/sensor>`_).

.. rubric:: Beispiel

.. code-block:: yaml

    climate:
      - platform: luxtronik_v1
        id: hot_water
        name: Brauchwarmwasserzubereitung
        visual:
          min_temperature: 30.0
          max_temperature: 65.0
          temperature_step:
            target_temperature: 0.5
            current_temperature: 0.1

Aktionen
========

Die Luxtronik-Plattform stellt verschiedene Aktionen zur Verfügung, um das Verhalten zu steuern oder die Luxtronik Heizungssteuerung zu programmieren.

Datensätze explizit anfragen
----------------------------

.. code-block:: yaml

    luxtronik_v1.request_datasets:
      id: my_luxtronik

Diese diagnostische Aktion kann verwendet werden, um abseits der regulären Aktualisierungsintervalle die konfigurierten Datensätze explizit anzufragen.

Parameter
~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Bereich
      - Benötigt
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - \-
      - ja
      - ID der :ref:`Luxtronik-Komponente <luxtronik-component>`

Betriebsart der Heizung setzen
------------------------------

.. code-block:: yaml

    luxtronik_v1.set_heating_mode:
      id: my_luxtronik
      mode: 0

Setzt die Betriebsart der Heizung auf den angegebenen Modus.

Parameter
~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Bereich
      - Benötigt
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - \-
      - ja
      - ID der :ref:`Luxtronik-Komponente <luxtronik-component>`
    * - ``mode``
      - Zahl
      - ``0``, ``1``, ``2``, ``3``, ``4``
      - ja
      - Betriebsart der Heizung

Folgende Betriebsarten werden unterstützt:

+-------------+-----------------------+
| Betriebsart | Beschreibung          |
+=============+=======================+
| ``0``       | Automatik             |
+-------------+-----------------------+
| ``1``       | Zweiter Wärmeerzeuger |
+-------------+-----------------------+
| ``2``       | Party                 |
+-------------+-----------------------+
| ``3``       | Ferien                |
+-------------+-----------------------+
| ``4``       | Aus                   |
+-------------+-----------------------+

Anstelle eines festen Zahlenwerts kann auch ein Lambda-Ausdruck verwendet werden, der den zu übergebenden Wert zurückgibt.

Betriebsart für die Brauchwarmwasserzubereitung setzen
------------------------------------------------------

.. code-block:: yaml

    luxtronik_v1.set_hot_water_mode:
      id: my_luxtronik
      mode: 0

Setzt die Betriebsart für die Brauchwarmwasserzubereitung auf den angegebenen Modus.

Parameter
~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Bereich
      - Benötigt
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - \-
      - ja
      - ID der :ref:`Luxtronik-Komponente <luxtronik-component>`
    * - ``mode``
      - Zahl
      - ``0``, ``1``, ``2``, ``3``, ``4``
      - ja
      - Betriebsart für die Warmwasserzubereitung

Folgende Betriebsarten werden unterstützt:

+-------------+-----------------------+
| Betriebsart | Beschreibung          |
+=============+=======================+
| ``0``       | Automatik             |
+-------------+-----------------------+
| ``1``       | Zweiter Wärmeerzeuger |
+-------------+-----------------------+
| ``2``       | Party                 |
+-------------+-----------------------+
| ``3``       | Ferien                |
+-------------+-----------------------+
| ``4``       | Aus                   |
+-------------+-----------------------+

Anstelle eines festen Zahlenwerts kann auch ein Lambda-Ausdruck verwendet werden, der den zu übergebenden Wert zurückgibt.

Soll-Temperatur für Brauchwarmwasser setzen
-------------------------------------------

.. code-block:: yaml

    luxtronik_v1.set_hot_water_set_temperature:
      id: my_luxtronik
      value: 46.0

Setzt die Soll-Temperatur für Brauchwarmwasser auf den angegebenen Wert.

Parameter
~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Einheit
      - Bereich
      - Benötigt
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - \-
      - \-
      - ja
      - ID der :ref:`Luxtronik-Komponente <luxtronik-component>`
    * - ``value``
      - Zahl
      - °C
      - 30.0 bis 65.0
      - ja
      - Zielwert für die Soll-Temperatur des Brauchwarmwassers

Anstelle eines festen Zahlenwerts kann auch ein Lambda-Ausdruck verwendet werden, der den zu übergebenden Wert zurückgibt.

Tägliche Brauchwarmwasser-Sperrzeiten setzen
--------------------------------------------

.. code-block:: yaml

    luxtronik_v1.set_hot_water_off_times_week:
      id: my_luxtronik
      start_1_hour: 1
      start_1_minute: 30
      end_1_hour: 4
      end_1_minute: 0
      start_2_hour: 11
      start_2_minute: 0
      end_2_hour: 13
      end_2_minute: 30

Setzt die täglichen Sperrzeiten für die Warmwasserzubereitung.

Parameter
~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Bereich
      - Benötigt
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - \-
      - ja
      - ID der :ref:`Luxtronik-Komponente <luxtronik-component>`
    * - ``start_1_hour``
      - Zahl
      - 0 bis 23
      - ja
      - Stundenwert des Beginns der ersten Sperrzeit
    * - ``start_1_minute``
      - Zahl
      - 0 bis 59
      - ja
      - Minutenwert des Beginns der ersten Sperrzeit
    * - ``end_1_hour``
      - Zahl
      - 0 bis 23
      - ja
      - Stundenwert des Endes der ersten Sperrzeit
    * - ``end_1_minute``
      - Zahl
      - 0 bis 59
      - ja
      - Minutenwert des Endes der ersten Sperrzeit
    * - ``start_2_hour``
      - Zahl
      - 0 bis 23
      - ja
      - Stundenwert des Beginns der zweiten Sperrzeit
    * - ``start_2_minute``
      - Zahl
      - 0 bis 59
      - ja
      - Minutenwert des Beginns der zweiten Sperrzeit
    * - ``end_2_hour``
      - Zahl
      - 0 bis 23
      - ja
      - Stundenwert des Endes der zweiten Sperrzeit
    * - ``end_2_minute``
      - Zahl
      - 0 bis 59
      - ja
      - Minutenwert des Endes der zweiten Sperrzeit

Anstelle eines festen Zahlenwerts kann bei allen Parametern auch ein Lambda-Ausdruck verwendet werden, der den zu übergebenden Wert zurückgibt.

Heizkurven setzen
-----------------

.. code-block:: yaml

    luxtronik_v1.set_heating_curves:
      id: my_luxtronik
      hc_return_offset: -1.0
      hc_endpoint: 32.0
      hc_parallel_shift: 22.0
      hc_night_setback: -0.5
      hc_const_return: 0.0
      mc1_endpoint: 0.0
      mc1_parallel_shift: 0.0
      mc1_night_setback: 0.0
      mc1_const_flow: 0.0

Setzt einige oder alle Aspekte der Heizkurven.

Parameter
~~~~~~~~~

.. list-table::
    :header-rows: 1

    * - Parameter
      - Typ
      - Einheit
      - Bereich
      - Benötigt
      - Beschreibung
    * - ``id``
      - `ID <https://www.esphome.io/guides/configuration-types#config-id>`_
      - \-
      - \-
      - ja
      - ID der :ref:`Luxtronik-Komponente <luxtronik-component>`
    * - ``hc_return_offset``
      - Zahl
      - °C
      - -5.0 |nbsp| bis |nbsp| 5.0
      - nein
      - Abweichung der Rücklauf-Temperatur zu der Temperatur der Heizkreis-Heizkurve
    * - ``hc_endpoint``
      - Zahl
      - °C
      - >= 0.0
      - nein
      - Endpunkt der Heizkreis-Heizkurve
    * - ``hc_parallel_shift``
      - Zahl
      - °C
      - >= 0.0
      - nein
      - Parallelverschiebung der Heizkreis-Heizkurve
    * - ``hc_night_setback``
      - Zahl
      - °C
      - <= 0.0
      - nein
      - Nachtabsenkung der Heizkreis-Heizkurve
    * - ``hc_const_return``
      - Zahl
      - °C
      - >= 0.0
      - nein
      - Festwert für den Rücklauf des Heizkreises
    * - ``mc1_endpoint``
      - Zahl
      - °C
      - >= 0.0
      - nein
      - Endpunkt der Mischkreis-1-Heizkurve
    * - ``mc1_parallel_shift``
      - Zahl
      - °C
      - >= 0.0
      - nein
      - Parallelverschiebung der Mischkreis-1-Heizkurve
    * - ``mc1_night_setback``
      - Zahl
      - °C
      - <= 0.0
      - nein
      - Nachtabsenkung der Mischkreis-1-Heizkurve
    * - ``mc1_const_flow``
      - Zahl
      - °C
      - >= 0.0
      - nein
      - Festwert für den Vorlauf des Mischkreises 1

Anstelle eines festen Zahlenwerts kann bei allen Parametern auch ein Lambda-Ausdruck verwendet werden, der den zu übergebenden Wert zurückgibt.

.. hint::

    Obwohl alle Heizkurven-Parameter optional sind, sollte aber mindestens ein Parameter angegeben werden, damit die Aktion Sinn macht. Fehlende Werte werden durch die aktuellen Werte der entsprechenden Sensoren ersetzt. Damit dies funktioniert, müssen alle relevanten Sensoren konfiguriert sein. Solltest du einzelne Sensoren der Heizkurven in deiner Hausautomatisierungs-Software nicht benötigen, deklariere sie in diesem Fall als "intern" statt sie aus der Konfiguration zu löschen (siehe Konfigurationsvariable ``internal`` in der Dokumentation der `ESPHome Sensorkomponenten <https://www.esphome.io/components/sensor>`_).
