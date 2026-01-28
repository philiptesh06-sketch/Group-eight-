class Reading:
    def __init__(self, type, staff_reading, station_name):
        self.type = type  # BS, IS, FS
        self.staff_reading = staff_reading
        self.station_name = station_name

class InstrumentSetup:
    def __init__(self, setup_id, HOC):
        self.setup_id = setup_id
        self.HOC = HOC
        self.readings = []

    def add_reading(self, reading):
        self.readings.append(reading)

    def calculate_RL(self, initial_RL):
        RLs = []
        current_RL = initial_RL
        for r in self.readings:
            if r.type == "BS":
                current_RL = self.HOC - r.staff_reading
            elif r.type == "FS":
                self.HOC = current_RL + r.staff_reading
            RLs.append(current_RL)
        return RLs

    def display_level_book(self):
        print(f"Setup ID: {self.setup_id}, HOC: {self.HOC}")
        for r in self.readings:
            print(f"{r.type} {r.staff_reading} at {r.station_name}")

    def export_to_file(self, filename):
        with open(filename, 'w') as f:
            f.write("Setup ID,HOC,Reading Type,Staff Reading,Station\n")
            for r in self.readings:
                f.write(f"{self.setup_id},{self.HOC},{r.type},{r.staff_reading},{r.station_name}\n")

# Main execution
if __name__ == "__main__":
    setup = InstrumentSetup(1, 100.0)
    setup.add_reading(Reading("BS", 1.5, "A"))
    setup.add_reading(Reading("IS", 2.0, "B"))
    setup.add_reading(Reading("FS", 1.2, "C"))

    setup.display_level_book()
    RLs = setup.calculate_RL(95.0)
    print("Reduced Levels:", RLs)

    setup.export_to_file("leveling_book.csv")
